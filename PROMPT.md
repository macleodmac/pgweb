# pglet v2: Greenfield Implementation Prompt

## Overview

Build a modern PostgreSQL database browser from scratch. Single-user tool, no auth system. A Go backend serves a React SPA and provides a JSON API backed by a per-project SQLite store for persistent state (saved queries, history, settings). The frontend is React + Vite + Tailwind + TanStack Query with Monaco Editor for SQL.

For reference, the original pgweb codebase is at https://github.com/sosedoff/pgweb — study its API surface, SQL introspection queries (`pkg/statements/`), and PostgreSQL client layer (`pkg/client/`) for context on how to interact with PostgreSQL. Do NOT copy code from it; write everything fresh.

---

## Architecture

### Directory Structure

```
pglet/
├── main.go
├── go.mod
├── Makefile
├── frontend/                    # Vite + React app
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── index.html
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── api/                 # API client layer
│       │   ├── client.ts        # fetch wrapper, base URL, error handling
│       │   ├── queries.ts       # TanStack Query hooks for every API endpoint
│       │   └── types.ts         # TypeScript types matching Go response shapes
│       ├── components/
│       │   ├── layout/
│       │   │   ├── AppShell.tsx          # Main layout: sidebar + tabs + content
│       │   │   ├── Sidebar.tsx           # Database objects tree
│       │   │   └── StatusBar.tsx         # Bottom bar: connection info, query duration
│       │   ├── editor/
│       │   │   ├── SqlEditor.tsx         # Monaco wrapper with PG autocomplete
│       │   │   └── autocomplete.ts       # Custom Monaco completion provider
│       │   ├── tabs/
│       │   │   ├── TabBar.tsx            # Tab strip with add/close
│       │   │   └── TabPanel.tsx          # Individual tab content container
│       │   ├── results/
│       │   │   ├── DataGrid.tsx          # Virtualized result table
│       │   │   ├── JsonbViewer.tsx       # Collapsible JSONB tree view
│       │   │   ├── CellDetail.tsx        # Modal/drawer for full cell content
│       │   │   └── Pagination.tsx        # Page controls
│       │   ├── saved-queries/
│       │   │   ├── SavedQueryList.tsx    # Sidebar or modal list of saved queries
│       │   │   └── SaveQueryDialog.tsx   # Save/edit dialog
│       │   ├── connection/
│       │   │   ├── ConnectionDialog.tsx  # Connect form (URL input)
│       │   │   └── DatabaseSwitcher.tsx  # Database dropdown
│       │   ├── ai/
│       │   │   ├── AiQueryDialog.tsx     # "Generate SQL" modal
│       │   │   └── useAiGenerate.ts      # Hook for LLM query generation
│       │   └── shared/
│       │       ├── ContextMenu.tsx
│       │       ├── SearchInput.tsx
│       │       └── Spinner.tsx
│       ├── stores/
│       │   ├── tabs.ts           # Tab state (zustand)
│       │   └── connection.ts     # Current connection state
│       └── lib/
│           ├── format.ts         # JSONB formatting, byte display, date formatting
│           └── keybindings.ts    # Keyboard shortcut definitions
├── pkg/
│   ├── api/                     # HTTP API (Gin)
│   │   ├── router.go            # Gin route setup
│   │   ├── middleware.go         # CORS, db-check, request logging
│   │   ├── handlers_connection.go   # connect, disconnect, switch DB
│   │   ├── handlers_schema.go       # databases, schemas, objects, tables, indexes
│   │   ├── handlers_query.go        # run, explain, analyze, cancel
│   │   ├── handlers_export.go       # CSV, JSON export
│   │   ├── handlers_saved.go        # CRUD for saved queries (SQLite-backed)
│   │   ├── handlers_history.go      # persistent query history (SQLite-backed)
│   │   ├── handlers_ai.go           # LLM query generation proxy
│   │   ├── helpers.go
│   │   └── types.go
│   ├── client/                  # PostgreSQL client (sqlx + lib/pq)
│   │   ├── client.go            # Connection, query execution, schema introspection
│   │   ├── result.go            # Result/Row/Pagination types
│   │   ├── codec.go             # Binary data encoding
│   │   └── util.go
│   ├── store/                   # SQLite persistence layer
│   │   ├── store.go             # Open/migrate/close the SQLite DB
│   │   ├── saved_queries.go     # CRUD: saved_queries table
│   │   ├── history.go           # CRUD: query_history table
│   │   ├── settings.go          # CRUD: settings table (AI API key, etc.)
│   │   └── migrations.go        # Embedded SQL migrations
│   ├── ai/                      # LLM integration
│   │   └── generate.go          # Schema-aware prompt builder + Anthropic API call
│   ├── cli/                     # CLI entrypoint
│   ├── command/                 # CLI flags/options
│   ├── connection/              # Connection string building
│   └── statements/              # Embedded SQL for PG introspection
├── static/                      # go:embed of frontend/dist
│   └── embed.go                 # go:embed frontend/dist/*
└── .pglet/                      # Project-level config (gitignored except config.toml)
    ├── pglet.db                 # SQLite store (gitignored)
    └── config.toml              # Project connection config (committable)
```

### Build Pipeline

1. `cd frontend && npm run build` produces `frontend/dist/` with `index.html`, JS chunks, CSS
2. `static/embed.go` uses `//go:embed ../frontend/dist/*` to embed the built assets
3. `go build -ldflags '...'` produces a single binary containing everything
4. **Dev mode**: Vite dev server on `:5173`, Go server on `:8081` with CORS enabled. Vite proxies `/api` to Go. `PGLET_DEV=1` env var skips embedded assets and serves from Vite.

The Makefile should have:
- `make dev-frontend` — starts Vite dev server
- `make dev-backend` — starts Go with `PGLET_DEV=1` and `--cors`
- `make dev` — runs both concurrently
- `make build` — builds frontend then Go binary
- `make clean` — removes `frontend/dist/` and Go binary

---

## SQLite Store (`pkg/store/`)

### Project Resolution

When pglet starts, it resolves the store location:

1. If `--store-dir` flag is set, use that path
2. Walk from CWD upward looking for `.pglet/` directory
3. If not found, use `~/.pglet/`
4. Create the directory and `pglet.db` if they don't exist

### Schema

Use `modernc.org/sqlite` (pure Go, no CGO required) for the SQLite driver.

```sql
-- Migrations are embedded via go:embed and run on startup

-- migration 001
CREATE TABLE IF NOT EXISTS saved_queries (
    id          TEXT PRIMARY KEY DEFAULT (hex(randomblob(8))),
    title       TEXT NOT NULL,
    description TEXT NOT NULL DEFAULT '',
    sql         TEXT NOT NULL,
    database    TEXT NOT NULL DEFAULT '',  -- scope to a specific database, empty = all
    tags        TEXT NOT NULL DEFAULT '',  -- comma-separated
    shared      INTEGER NOT NULL DEFAULT 0, -- 1 = exported to .pglet/queries/*.sql
    created_at  TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at  TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

-- migration 002
CREATE TABLE IF NOT EXISTS query_history (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    sql         TEXT NOT NULL,
    database    TEXT NOT NULL DEFAULT '',
    duration_ms INTEGER NOT NULL DEFAULT 0,
    row_count   INTEGER NOT NULL DEFAULT 0,
    error       TEXT NOT NULL DEFAULT '',
    executed_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
CREATE INDEX IF NOT EXISTS idx_history_executed_at ON query_history(executed_at DESC);

-- migration 003
CREATE TABLE IF NOT EXISTS settings (
    key   TEXT PRIMARY KEY,
    value TEXT NOT NULL DEFAULT ''
);
INSERT OR IGNORE INTO settings (key, value) VALUES ('ai_api_key', '');
INSERT OR IGNORE INTO settings (key, value) VALUES ('ai_model', '');
```

### Store API (Go)

```go
type Store struct {
    db *sql.DB
}

func Open(path string) (*Store, error)              // open + run migrations
func (s *Store) Close() error

// Saved queries
func (s *Store) ListSavedQueries(database string) ([]SavedQuery, error)
func (s *Store) GetSavedQuery(id string) (*SavedQuery, error)
func (s *Store) CreateSavedQuery(q SavedQuery) (*SavedQuery, error)
func (s *Store) UpdateSavedQuery(q SavedQuery) error
func (s *Store) DeleteSavedQuery(id string) error

// History
func (s *Store) AddHistoryEntry(e HistoryEntry) error
func (s *Store) ListHistory(limit, offset int) ([]HistoryEntry, int, error)  // entries + total count
func (s *Store) ClearHistory() error

// Settings
func (s *Store) GetSetting(key string) (string, error)
func (s *Store) SetSetting(key, value string) error
func (s *Store) GetAllSettings() (map[string]string, error)
```

---

## Backend API (`pkg/api/`)

All endpoints are JSON. The API prefix is `/api` (configurable via `--prefix`).

### Connection Endpoints (handlers_connection.go)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/connect` | Connect via URL string |
| POST | `/api/disconnect` | Close connection |
| POST | `/api/switchdb` | Switch to different database on same server |
| GET | `/api/connection` | Current connection info (host, user, db, version) |
| GET | `/api/databases` | List all databases on server |
| GET | `/api/info` | App version, feature flags |

The connection dialog accepts a PostgreSQL URL (`postgres://user:pass@host:port/db`). On startup, if `--url` is passed as a CLI flag, the frontend skips the dialog and connects automatically.

### Schema Endpoints (handlers_schema.go)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/schemas` | List schemas |
| GET | `/api/objects` | All objects grouped by schema and type |
| GET | `/api/tables/:table` | Table column definitions |
| GET | `/api/tables/:table/rows` | Paginated table data (sort, filter, limit, offset) |
| GET | `/api/tables/:table/info` | Table size, row estimate |
| GET | `/api/tables/:table/indexes` | Table indexes |
| GET | `/api/tables/:table/constraints` | Table constraints |
| GET | `/api/tables_stats` | All tables size/row stats |
| GET | `/api/functions/:id` | Function definition |
| GET | `/api/server_settings` | PostgreSQL server settings |
| GET | `/api/activity` | Running queries (`pg_stat_activity`) |

### Query Endpoints (handlers_query.go)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/query` | Execute SQL. Body: `{ "query": "SELECT ...", "tab_id": "..." }` |
| POST | `/api/explain` | EXPLAIN the query |
| POST | `/api/analyze` | EXPLAIN ANALYZE the query |
| POST | `/api/query/cancel` | Cancel running query for a tab |

**Query cancellation**: Each tab gets a `context.Context` stored server-side in a map keyed by tab ID. When `/api/query/cancel` is called with a `tab_id`, the server calls `cancel()` on that context. The PostgreSQL driver respects context cancellation and sends a cancel signal to the PG backend.

```go
// In handlers_query.go
var (
    runningQueries   = map[string]context.CancelFunc{} // tab_id -> cancel
    runningQueriesMu sync.Mutex
)

func RunQuery(c *gin.Context) {
    var req struct {
        Query string `json:"query"`
        TabID string `json:"tab_id"`
    }
    c.BindJSON(&req)

    ctx, cancel := context.WithCancel(c.Request.Context())

    runningQueriesMu.Lock()
    if prev, ok := runningQueries[req.TabID]; ok {
        prev()
    }
    runningQueries[req.TabID] = cancel
    runningQueriesMu.Unlock()

    defer func() {
        runningQueriesMu.Lock()
        delete(runningQueries, req.TabID)
        runningQueriesMu.Unlock()
        cancel()
    }()

    result, err := client.QueryWithContext(ctx, req.Query)
    // ... handle result, write to history
}

func CancelQuery(c *gin.Context) {
    var req struct {
        TabID string `json:"tab_id"`
    }
    c.BindJSON(&req)

    runningQueriesMu.Lock()
    if cancel, ok := runningQueries[req.TabID]; ok {
        cancel()
    }
    runningQueriesMu.Unlock()

    c.JSON(200, gin.H{"success": true})
}
```

### Saved Query Endpoints (handlers_saved.go)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/saved-queries` | List saved queries. Optional `?database=` filter |
| GET | `/api/saved-queries/:id` | Get a single saved query |
| POST | `/api/saved-queries` | Create saved query. Body: `{ title, sql, description?, database?, tags? }` |
| PUT | `/api/saved-queries/:id` | Update saved query |
| DELETE | `/api/saved-queries/:id` | Delete saved query |

All backed by the SQLite store.

### History Endpoints (handlers_history.go)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/history` | List history. `?limit=50&offset=0` |
| DELETE | `/api/history` | Clear all history |

History entries are automatically created when queries execute (in `RunQuery`). Each entry records: SQL, database name, duration, row count, error message, timestamp.

### Export Endpoints (handlers_export.go)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/query?format=csv` | Export query results as CSV |
| GET | `/api/query?format=json` | Export query results as JSON |

### AI Endpoints (handlers_ai.go)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/ai/generate` | Generate SQL from natural language |
| GET | `/api/settings` | Get all settings (includes AI config) |
| PUT | `/api/settings` | Update settings. Body: `{ key: value, ... }` |

#### AI Generate Flow

1. Frontend sends `{ prompt: "show me all users who signed up last month", database: "myapp" }`
2. Backend fetches the current schema context: table names, column names+types for all tables in the current database
3. Backend constructs a system prompt containing the schema, then sends the user's natural language prompt to the Anthropic API
4. Backend returns `{ sql: "SELECT * FROM users WHERE created_at >= ...", explanation: "..." }`

The AI feature is entirely optional. If no API key is configured, the AI button is hidden in the UI.

```go
// pkg/ai/generate.go
type GenerateRequest struct {
    Prompt   string
    Schema   []TableSchema  // table name + columns with types
    Dialect  string         // "postgresql"
}

type GenerateResponse struct {
    SQL         string `json:"sql"`
    Explanation string `json:"explanation"`
}

func Generate(ctx context.Context, apiKey, model string, req GenerateRequest) (*GenerateResponse, error)
```

Use the Anthropic Messages API directly via HTTP (no SDK). Default model: `claude-sonnet-4-5-20250929`.

---

## Frontend (`frontend/`)

### Tech Stack

- **React 19** + TypeScript
- **Vite 6** — bundler, dev server, HMR
- **Tailwind CSS v4** — utility-first styling, no component library
- **TanStack Query v5** — server state, caching, refetch
- **Monaco Editor** (`@monaco-editor/react`) — SQL editing with autocomplete
- **Zustand** — minimal client state (tabs, UI preferences)
- **TanStack Virtual** — virtualized scrolling for large result sets
- No routing library — single-page app, all state is local

### Layout

```
┌─────────────────────────────────────────────────────────┐
│ [Tab 1] [Tab 2] [Tab 3] [+]                      [⚙]  │
├────────────┬────────────────────────────────────────────┤
│            │  ┌─────────────────────────────────────┐   │
│  Database  │  │  Monaco SQL Editor                  │   │
│  Objects   │  │                                     │   │
│  Tree      │  │                                     │   │
│            │  └─────────────────────────────────────┘   │
│  ─Tables   │  [▶ Run] [Explain ▾] [Cancel] [Save]      │
│   users    │  [AI Generate]                             │
│   orders   │                                            │
│   products │  ┌─────────────────────────────────────┐   │
│  ─Views    │  │  Results Data Grid                  │   │
│   v_active │  │  col1  │ col2  │ jsonb_col │ ...    │   │
│  ─Funcs    │  │  val   │ val   │ {▶}       │ ...    │   │
│            │  │  val   │ val   │ {▶}       │ ...    │   │
│            │  │        (virtualized scroll)          │   │
│            │  └─────────────────────────────────────┘   │
│            │  ── Rows ── Structure ── Indexes ──────    │
├────────────┴────────────────────────────────────────────┤
│ Connected: mydb@localhost:5432 │ PG 16.2 │ 234ms │ 1k  │
└─────────────────────────────────────────────────────────┘
```

### Dark Mode

Support light and dark modes from the start using Tailwind's `dark:` variant. Respect the system preference via `prefers-color-scheme`, with a manual toggle in settings. Monaco editor theme should match (light theme / VS Dark).

### Tab System

Each tab is an independent workspace:

```typescript
interface Tab {
  id: string
  title: string               // "Query 1", "users", or saved query title
  type: 'query' | 'table'     // query tab or table browser tab
  // Query tab state
  sql: string                  // Current editor content
  savedQueryId?: string        // If loaded from saved query
  // Table tab state
  tableName?: string
  activeView?: 'rows' | 'structure' | 'indexes' | 'constraints'
}
```

- Tabs are managed by Zustand store
- Opening a table from the sidebar opens a table tab (or focuses existing one for that table)
- The [+] button creates a new query tab
- Closing last tab creates a fresh query tab
- Each query tab has its own Monaco editor instance, result set, and cancellation state

### SQL Editor (Monaco)

Monaco configuration:
- Language: `pgsql` (register custom language or use `sql` with PG keywords)
- Theme: match the app theme (light/dark based on Tailwind `dark:` mode)
- Minimap: off
- Line numbers: on
- Font: `JetBrains Mono` or system monospace
- Key bindings:
  - `Cmd/Ctrl+Enter` — run query
  - `Cmd/Ctrl+Shift+Enter` — run selected text only
  - `Cmd/Ctrl+E` — explain query
  - `Cmd/Ctrl+S` — save query
  - `Escape` — cancel running query

#### SQL Autocomplete

Custom Monaco `CompletionItemProvider` that provides:

1. **SQL keywords**: `SELECT`, `FROM`, `WHERE`, `JOIN`, etc.
2. **Table names**: fetched from `/api/objects` (cached by TanStack Query)
3. **Column names**: when cursor is after a table reference, suggest columns from `/api/tables/:table`
4. **Schema-qualified names**: `schema.table` completion
5. **Functions**: PostgreSQL built-in functions + user-defined from `/api/objects`

The completion provider reads from TanStack Query's cache directly — no additional API calls during typing. Schema data is pre-fetched when a connection is established and refreshed when the user clicks the refresh button or switches databases.

```typescript
// autocomplete.ts
import { queryClient } from '../api/client'

const completionProvider: monaco.languages.CompletionItemProvider = {
  provideCompletionItems(model, position) {
    const objects = queryClient.getQueryData(['objects']) as SchemaObjects
    const word = model.getWordUntilPosition(position)

    const suggestions: monaco.languages.CompletionItem[] = []

    // Add table names
    for (const [schema, objs] of Object.entries(objects)) {
      for (const table of objs.table) {
        suggestions.push({
          label: schema === 'public' ? table.name : `${schema}.${table.name}`,
          kind: monaco.languages.CompletionItemKind.Class,
          insertText: schema === 'public' ? `"${table.name}"` : `"${schema}"."${table.name}"`,
        })
      }
    }

    // Add columns for tables referenced in the current query
    // Parse the SQL to find FROM/JOIN table references, then look up cached column data
    // ...

    return { suggestions }
  }
}
```

### Results Data Grid

The data grid is the most performance-critical component.

- **Virtualized**: Use TanStack Virtual for row virtualization. Only render rows visible in the viewport + a small overscan buffer.
- **Column resizing**: Drag column borders to resize. Persist widths per-table in local state.
- **Column sorting**: Click header to sort. Sends `sort_column` and `sort_order` to the API for table browsing; for query results, sort client-side.
- **Cell overflow**: Truncate with ellipsis. Click to open `CellDetail` drawer showing full content.
- **NULL display**: Render `NULL` values as a distinct dimmed label, not empty string.
- **Copy**: Click cell to copy value. Right-click for context menu (copy row as JSON, copy column values, filter by value).
- **Row numbers**: Show row index on the left.

### JSONB Formatting

When a cell contains a JSON/JSONB value (detected by checking if the string starts with `{` or `[` and parses as valid JSON):

1. **In the grid cell**: Show a compact preview (`{name: "...", age: 30}`) truncated to fit, with a `{▶}` expand icon
2. **In the CellDetail view**: Render a collapsible tree viewer:
   - Collapsible nodes for objects and arrays
   - Syntax highlighting (keys in one color, strings in another, numbers in another)

Build the tree viewer from scratch using recursive React components and Tailwind. No external JSON viewer library. A `<JsonNode>` component that renders based on type:
- Object: `{` + indented key-value pairs + `}`
- Array: `[` + indexed items + `]`
- String: green, with quotes
- Number: blue
- Boolean: purple
- Null: dimmed italic

```typescript
// JsonbViewer.tsx
interface JsonbViewerProps {
  data: unknown          // Parsed JSON value
  initialExpanded?: number  // Depth to auto-expand (default: 2)
}
```

### Saved Queries

The saved queries panel is accessible from:
1. A sidebar section below the database objects tree
2. A keyboard shortcut (`Cmd/Ctrl+O` to open saved query browser)

Features:
- List view with title, description preview, database scope, tags
- Search/filter by title or tag
- Click to open in a new tab (or replace current tab's SQL)
- Create: `Cmd/Ctrl+S` in editor opens save dialog. Pre-fills SQL from editor.
- Edit: rename, update description, change tags
- Delete with confirmation
- **Team shared queries**: Queries marked as "shared" are exported to `.pglet/queries/<title>.sql` as plain SQL files with a metadata header comment. These files can be committed to the repo. On startup, pglet reads these files and imports them into the SQLite store (upsert by filename).

Shared query file format:
```sql
-- pglet-query
-- @title: Monthly active users
-- @description: Count of users with activity in the last 30 days
-- @database: *
-- @tags: analytics, users

SELECT count(DISTINCT user_id)
FROM events
WHERE created_at > now() - interval '30 days';
```

### AI Query Generation

The AI Generate button opens a modal dialog:

1. Text input for natural language prompt
2. "Generate" button sends to `/api/ai/generate`
3. Response shows the generated SQL + explanation
4. "Insert" button puts the SQL into the active editor
5. "Run" button inserts and immediately executes

The modal shows a loading state during generation. If no API key is configured, clicking the button shows a prompt to configure one in settings.

Settings page (accessible from gear icon in top-right):
- API Key field (password input, stored in SQLite settings table)
- Model field (text input, default: `claude-sonnet-4-5-20250929`)

### TanStack Query Integration

Every API call goes through TanStack Query hooks:

```typescript
// api/queries.ts

// Schema data — cached aggressively, refreshed manually
export function useObjects() {
  return useQuery({
    queryKey: ['objects'],
    queryFn: () => api.get('/api/objects'),
    staleTime: Infinity,  // Only refetch on manual refresh
  })
}

export function useTableRows(table: string, opts: RowsOptions) {
  return useQuery({
    queryKey: ['table-rows', table, opts],
    queryFn: () => api.get(`/api/tables/${table}/rows`, { params: opts }),
    placeholderData: keepPreviousData,  // Keep showing old page while loading next
  })
}

// Queries — use mutation for execution
export function useRunQuery() {
  return useMutation({
    mutationFn: (params: { query: string; tabId: string }) =>
      api.post('/api/query', params),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['history'] })
    },
  })
}

// Saved queries
export function useSavedQueries(database?: string) {
  return useQuery({
    queryKey: ['saved-queries', database],
    queryFn: () => api.get('/api/saved-queries', { params: { database } }),
  })
}

export function useSaveMutation() {
  return useMutation({
    mutationFn: (q: SavedQueryInput) => api.post('/api/saved-queries', q),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['saved-queries'] }),
  })
}

// Cancel
export function useCancelQuery() {
  return useMutation({
    mutationFn: (tabId: string) => api.post('/api/query/cancel', { tab_id: tabId }),
  })
}
```

### Query Cancellation UX

When a query is running:
1. The "Run" button changes to "Cancel" (red)
2. The status bar shows an animated spinner + elapsed time
3. Pressing Escape or clicking Cancel sends POST `/api/query/cancel` with the tab ID
4. The server cancels the context, PG gets the cancel signal
5. The frontend receives an error response, displays "Query cancelled" (not an error banner — a neutral info message)
6. Tab-scoped: cancelling in Tab 1 doesn't affect Tab 2's running query

### Connection Flow

On startup, if pglet was started with `--url`, the frontend skips the connection dialog and loads directly. Otherwise:

1. Show connection dialog (full-screen overlay)
2. Single input for PostgreSQL URL (`postgres://user:pass@host:port/db`)
3. On successful connect, dialog closes, sidebar populates with database objects
4. Connection info appears in status bar

---

## CLI Flags

```go
Host     string `long:"host" description:"PostgreSQL server host" default:"localhost"`
Port     int    `long:"port" description:"PostgreSQL server port" default:"5432"`
User     string `long:"user" description:"Database user"`
Pass     string `long:"pass" description:"Database password"`
DbName   string `long:"db" description:"Database name"`
URL      string `long:"url" description:"Database connection string (postgres://...)"`
Ssl      string `long:"ssl" description:"SSL mode" default:"disable"`
Bind     string `long:"bind" description:"HTTP server bind address" default:"localhost"`
Listen   int    `long:"listen" description:"HTTP server listen port" default:"8081"`
Prefix   string `long:"prefix" description:"URL prefix for API" default:"/"`
OpenBrowser bool `long:"open" description:"Open browser on start"`
StoreDir string `long:"store-dir" description:"Directory for SQLite store and project config"`
Dev      bool   `long:"dev" description:"Enable development mode (CORS, no embedded assets)"`
Cors     bool   `long:"cors" description:"Enable CORS headers"`
```

---

## What We're NOT Building

- No multi-user support or user accounts
- No authentication system
- No session management (single connection, single user)
- No SSH tunnel support
- No bookmarks
- No individual connection fields UI (URL only)
- No third-party connect backends
- No real-time/WebSocket features (polling is fine for activity view)
- No database write GUI (INSERT/UPDATE forms) — queries only
- No ER diagram visualization
- No migration management
- No XML export
- No pg_dump export
- No Prometheus metrics
- No i18n
- No mobile responsiveness (desktop tool)
- No drag-to-reorder tabs

---

## Implementation Order

1. **Frontend scaffold**: Vite + React + Tailwind + TypeScript. Get `npm run build` producing `dist/`. Get `go:embed` serving it. Verify the build pipeline end-to-end produces a working binary.
2. **Connection flow**: Connection dialog → POST `/api/connect` → sidebar loads objects.
3. **Tab system + Monaco editor**: Tab bar with add/close, Monaco mounted in each tab, run query flow working end-to-end.
4. **Results data grid**: Virtualized table rendering query results. Column resize. NULL display. Pagination for table browsing.
5. **SQLite store**: `pkg/store/` with migrations. Wire up saved queries CRUD endpoints.
6. **Saved queries UI**: Save dialog, saved queries list, load into editor.
7. **Query history**: SQLite-backed persistent history. History panel in UI.
8. **Query cancellation**: Context-based cancel on backend, cancel button UX.
9. **JSONB viewer**: Detect JSON cells, render tree viewer in CellDetail.
10. **SQL autocomplete**: Custom Monaco completion provider reading from TanStack Query cache.
11. **AI query generation**: `pkg/ai/`, settings UI, generate modal (Anthropic API only).
12. **Team shared queries**: Export/import `.pglet/queries/*.sql` files.
13. **Dark mode**: System preference detection + manual toggle. Monaco theme sync.
14. **Polish**: Keyboard shortcuts, context menus, status bar, table/view info panels, export buttons.
