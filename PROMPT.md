# pgweb v2: Greenfield Implementation Prompt

## Overview

Rewrite pgweb from the ground up as a modern PostgreSQL database browser. Single-user tool, no auth system. The Go backend serves a React SPA and provides a JSON API backed by a per-project SQLite store for persistent state (saved queries, history, settings). The frontend is React + Vite + Tailwind + TanStack Query with Monaco Editor for SQL.

The existing Go backend is a Gin-based HTTP API (`pkg/api/`, `pkg/client/`, `pkg/cli/`) with `go:embed` for static assets. The current frontend is vanilla jQuery + Ace Editor + Bootstrap 3, served from `static/`. **We are replacing the entire frontend and significantly restructuring the backend**, but the core PostgreSQL interaction layer (`pkg/client/`) and connection infrastructure (bookmarks, SSH tunnels) are battle-tested and should be preserved and extended, not rewritten from scratch.

---

## Architecture

### Directory Structure

```
pgweb/
├── main.go
├── go.mod
├── Makefile
├── frontend/                    # Vite + React app (new)
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.ts
│   ├── postcss.config.js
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
│       │   │   ├── TabBar.tsx            # Tab strip with add/close/reorder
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
│       │   │   ├── ConnectionDialog.tsx  # Connect form (URL, standard, SSH, bookmark)
│       │   │   └── DatabaseSwitcher.tsx  # Database dropdown
│       │   ├── ai/
│       │   │   ├── AiQueryDialog.tsx     # "Generate SQL" modal
│       │   │   └── useAiGenerate.ts      # Hook for LLM query generation
│       │   └── shared/
│       │       ├── ContextMenu.tsx
│       │       ├── SearchInput.tsx
│       │       └── Spinner.tsx
│       ├── stores/
│       │   ├── tabs.ts           # Tab state (zustand or context)
│       │   └── connection.ts     # Current connection state
│       └── lib/
│           ├── format.ts         # JSONB formatting, byte display, date formatting
│           └── keybindings.ts    # Keyboard shortcut definitions
├── pkg/
│   ├── api/                     # Restructured HTTP API
│   │   ├── router.go            # Gin route setup
│   │   ├── middleware.go         # CORS, db-check, request logging
│   │   ├── handlers_connection.go   # connect, disconnect, switch DB
│   │   ├── handlers_schema.go       # databases, schemas, objects, tables, indexes
│   │   ├── handlers_query.go        # run, explain, analyze, cancel
│   │   ├── handlers_export.go       # CSV, JSON, XML, pg_dump
│   │   ├── handlers_saved.go        # CRUD for saved queries (SQLite-backed)
│   │   ├── handlers_history.go      # persistent query history (SQLite-backed)
│   │   ├── handlers_ai.go           # LLM query generation proxy
│   │   ├── helpers.go
│   │   └── types.go
│   ├── client/                  # PRESERVE — PostgreSQL client (sqlx + lib/pq)
│   │   ├── client.go            # Connection, query execution, schema introspection
│   │   ├── result.go            # Result/Row/Pagination types
│   │   ├── dump.go              # pg_dump export
│   │   ├── tunnel.go            # SSH tunnel
│   │   ├── codec.go             # Binary data encoding
│   │   └── util.go
│   ├── store/                   # NEW — SQLite persistence layer
│   │   ├── store.go             # Open/migrate/close the SQLite DB
│   │   ├── saved_queries.go     # CRUD: saved_queries table
│   │   ├── history.go           # CRUD: query_history table
│   │   ├── settings.go          # CRUD: settings table (AI API key, etc.)
│   │   └── migrations.go        # Embedded SQL migrations
│   ├── ai/                      # NEW — LLM integration
│   │   ├── generate.go          # Schema-aware prompt builder + API call
│   │   └── providers.go         # OpenAI / Anthropic provider abstraction
│   ├── bookmarks/               # PRESERVE — TOML bookmark files
│   ├── cli/                     # PRESERVE — CLI entrypoint, restructured
│   ├── command/                 # PRESERVE — CLI flags/options
│   ├── connection/              # PRESERVE — connection string building
│   ├── statements/              # PRESERVE — embedded SQL for PG introspection
│   ├── shared/                  # PRESERVE — SSHInfo type
│   ├── history/                 # REMOVE — replaced by SQLite store
│   ├── queries/                 # REMOVE — replaced by SQLite saved queries
│   ├── connect/                 # REMOVE — third-party connect backend (not needed)
│   └── metrics/                 # PRESERVE — Prometheus metrics
├── static/                      # Replaced by go:embed of frontend/dist
│   └── embed.go                 # go:embed frontend/dist/*
└── .pgweb/                      # Example project-level config (gitignored except config.toml)
    ├── pgweb.db                 # SQLite store (gitignored)
    └── config.toml              # Project connection config (committable)
```

### Build Pipeline

1. `cd frontend && npm run build` → produces `frontend/dist/` with `index.html`, JS chunks, CSS
2. `static/embed.go` uses `//go:embed ../frontend/dist/*` to embed the built assets
3. `go build -ldflags '...'` produces a single binary containing everything
4. **Dev mode**: Vite dev server on `:5173`, Go server on `:8081` with CORS enabled. Vite proxies `/api` to Go. `PGWEB_DEV=1` env var skips embedded assets and serves from Vite.

The Makefile should have:
- `make dev-frontend` — starts Vite dev server
- `make dev-backend` — starts Go with `PGWEB_DEV=1` and `--cors`
- `make dev` — runs both concurrently
- `make build` — builds frontend then Go binary
- `make clean` — removes `frontend/dist/` and Go binary

---

## SQLite Store (`pkg/store/`)

### Project Resolution

When pgweb starts, it resolves the store location:

1. If `--store-dir` flag is set, use that path
2. Walk from CWD upward looking for `.pgweb/` directory
3. If not found, use `~/.pgweb/`
4. Create the directory and `pgweb.db` if they don't exist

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
    shared      INTEGER NOT NULL DEFAULT 0, -- 1 = exported to .pgweb/queries/*.sql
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
-- Default settings
INSERT OR IGNORE INTO settings (key, value) VALUES ('ai_provider', '');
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

These remain largely the same as existing pgweb:

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/connect` | Connect via URL, standard fields, or bookmark ID |
| POST | `/api/disconnect` | Close connection |
| POST | `/api/switchdb` | Switch to different database on same server |
| GET | `/api/connection` | Current connection info (host, user, db, version) |
| GET | `/api/databases` | List all databases on server |
| GET | `/api/bookmarks` | List available bookmarks |
| GET | `/api/info` | App version, feature flags |

### Schema Endpoints (handlers_schema.go)

Preserved from existing:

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
| POST | `/api/query/cancel` | **NEW**: Cancel running query for a tab |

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
    // Cancel any existing query for this tab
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

    result, err := DB(c).QueryWithContext(ctx, req.Query)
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

This requires adding a `QueryWithContext(ctx, query)` method to `pkg/client/Client` that uses the provided context instead of creating one from the timeout setting. The existing `query()` method creates its own context — the new method should accept an external one.

### Saved Query Endpoints (handlers_saved.go) — NEW

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/saved-queries` | List saved queries. Optional `?database=` filter |
| GET | `/api/saved-queries/:id` | Get a single saved query |
| POST | `/api/saved-queries` | Create saved query. Body: `{ title, sql, description?, database?, tags? }` |
| PUT | `/api/saved-queries/:id` | Update saved query |
| DELETE | `/api/saved-queries/:id` | Delete saved query |

All backed by the SQLite store.

### History Endpoints (handlers_history.go) — NEW (replaces in-memory history)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/history` | List history. `?limit=50&offset=0` |
| DELETE | `/api/history` | Clear all history |

History entries are automatically created when queries execute successfully (in `RunQuery`). Each entry records: SQL, database name, duration, row count, error message, timestamp.

### Export Endpoints (handlers_export.go)

Preserved from existing:

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/export` | pg_dump export (SQL gzipped) |
| GET | `/api/query?format=csv` | Export query results as CSV |
| GET | `/api/query?format=json` | Export query results as JSON |
| GET | `/api/tables_stats?format=csv&export=true` | Export table stats |

### AI Endpoints (handlers_ai.go) — NEW

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/ai/generate` | Generate SQL from natural language |
| GET | `/api/settings` | Get all settings (includes AI config) |
| PUT | `/api/settings` | Update settings. Body: `{ key: value, ... }` |

#### AI Generate Flow

1. Frontend sends `{ prompt: "show me all users who signed up last month", database: "myapp" }`
2. Backend fetches the current schema context: table names, column names+types for all tables in the current database (using existing `Objects()` and `Table()` client methods)
3. Backend constructs a system prompt containing the schema, then sends the user's natural language prompt to the configured LLM provider
4. Backend returns `{ sql: "SELECT * FROM users WHERE created_at >= ...", explanation: "..." }`

The AI feature is entirely optional — the settings page in the UI has fields for provider (OpenAI/Anthropic), API key, and model. If no key is configured, the AI button is hidden.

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

func Generate(ctx context.Context, provider Provider, req GenerateRequest) (*GenerateResponse, error)
```

Provider interface:
```go
type Provider interface {
    Complete(ctx context.Context, systemPrompt, userPrompt string) (string, error)
}
```

Implementations for OpenAI and Anthropic, using their HTTP APIs directly (no SDKs, keep dependencies minimal). The provider is selected based on the `ai_provider` setting.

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
│  ─Tables   │  [▶ Run] [Explain ▾] [Cancel] [💾 Save]   │
│   users    │  [🤖 AI Generate]                          │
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
- Tabs are reorderable via drag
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
2. **In the CellDetail view**: Render a fully interactive tree viewer:
   - Collapsible nodes for objects and arrays
   - Syntax highlighting (keys in one color, strings in another, numbers in another)
   - Copy path button (e.g. `data.users[0].email`)
   - Copy value button
   - Search/filter within the JSON
   - Raw JSON toggle with pretty-printing

```typescript
// JsonbViewer.tsx
interface JsonbViewerProps {
  data: unknown          // Parsed JSON value
  initialExpanded?: number  // Depth to auto-expand (default: 2)
}
```

Build the tree viewer from scratch using recursive React components and Tailwind. No external JSON viewer library — they're all heavy and opinionated. A `<JsonNode>` component that renders based on type:
- Object: `{` + indented key-value pairs + `}`
- Array: `[` + indexed items + `]`
- String: green, with quotes
- Number: blue
- Boolean: purple
- Null: dimmed italic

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
- **Team shared queries**: Queries marked as "shared" are exported to `.pgweb/queries/<title>.sql` as plain SQL files with a metadata header comment. These files can be committed to the repo. On startup, pgweb reads these files and imports them into the SQLite store (upsert by filename).

Shared query file format (compatible with the existing `pkg/queries` metadata format for migration ease):
```sql
-- pgweb-query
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
- AI Provider dropdown: OpenAI, Anthropic
- API Key field (password input, stored in SQLite)
- Model field (text input with sensible defaults)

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
      // Invalidate history so it refetches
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

On startup, if pgweb was started with `--url` or `--bookmark`, the frontend skips the connection dialog and loads directly. Otherwise:

1. Show connection dialog (full-screen overlay)
2. Three modes: URL scheme, Standard fields, Bookmarks dropdown
3. On successful connect, dialog closes, sidebar populates with database objects
4. Connection info appears in status bar

SSH tunnel fields are shown when "SSH" mode is selected (same fields as existing pgweb).

---

## CLI Changes (`pkg/command/options.go`)

New flags to add:

```go
StoreDir    string `long:"store-dir" description:"Directory for SQLite store and project config"`
Dev         bool   `long:"dev" description:"Enable development mode (CORS, no embedded assets)"`
```

Remove these flags (features we're dropping):
- `--sessions` — no multi-session support
- `--connect-backend` / `--connect-token` / `--connect-headers` — no third-party auth backends
- `--no-idle-timeout` / `--idle-timeout` — single user, no need for idle cleanup
- `--bookmarks-only` — unnecessary restriction for single-user

Keep all other flags as-is.

---

## Key Implementation Details

### go:embed for Frontend Assets

```go
// static/embed.go
package static

import (
    "embed"
    "io/fs"
    "net/http"
    "os"
)

//go:embed all:dist
var assets embed.FS

func GetHandler() http.Handler {
    if os.Getenv("PGWEB_DEV") == "1" {
        // In dev mode, don't serve — Vite handles it
        return http.NotFoundHandler()
    }
    dist, _ := fs.Sub(assets, "dist")
    return http.FileServerFS(dist)
}
```

In dev mode, the Gin server only serves `/api/*` routes. The Vite dev server handles all other requests and proxies `/api` to the Go backend.

### Frontend Vite Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  build: {
    outDir: '../static/dist',
    emptyOutDir: true,
  },
  server: {
    proxy: {
      '/api': 'http://localhost:8081',
    },
  },
})
```

### History Integration with Query Execution

Every query executed through `RunQuery` also records to the SQLite history:

```go
func RunQuery(c *gin.Context) {
    // ... execute query ...

    // Record in SQLite history (non-blocking, best-effort)
    go func() {
        store.AddHistoryEntry(store.HistoryEntry{
            SQL:        req.Query,
            Database:   connCtx.Database,
            DurationMs: result.Stats.QueryDuration,
            RowCount:   result.Stats.RowsCount,
            Error:      errMsg,
        })
    }()
}
```

### Preserving pkg/client

The `pkg/client` package is the heart of pgweb. It must be preserved with these additions:

1. **`QueryWithContext(ctx context.Context, query string) (*Result, error)`** — Like `Query()` but accepts an external context for cancellation support. The existing `query()` private method already creates a context internally; the new method should pass the provided one through.

2. **`GetTableColumns(table string) ([]Column, error)`** — Returns structured column info (name, type, nullable, default) for autocomplete. Can be derived from the existing `Table()` method's result, but providing a typed return is cleaner.

3. **`CancelContext` field or similar** — Not needed if we use `QueryWithContext` properly.

Do NOT change the existing method signatures — add new ones alongside them.

---

## What We're NOT Building

- No multi-user support or user accounts
- No authentication system (beyond the existing HTTP basic auth flag)
- No session management (single connection, single user)
- No third-party connect backends
- No real-time/WebSocket features (polling is fine for activity view)
- No database write GUI (INSERT/UPDATE forms) — queries only
- No ER diagram visualization
- No migration management
- No dark mode in v1 (but Tailwind makes it easy to add later)
- No i18n
- No mobile responsiveness (desktop tool)

---

## Implementation Order

1. **Frontend scaffold**: Vite + React + Tailwind + TypeScript. Get `npm run build` producing `dist/`. Get `go:embed` serving it. Verify the build pipeline end-to-end produces a working binary.
2. **Connection flow**: Connection dialog → POST `/api/connect` → sidebar loads objects. Port existing handlers.
3. **Tab system + Monaco editor**: Tab bar with add/close, Monaco mounted in each tab, run query flow working end-to-end.
4. **Results data grid**: Virtualized table rendering query results. Column resize. NULL display. Pagination for table browsing.
5. **SQLite store**: `pkg/store/` with migrations. Wire up saved queries CRUD endpoints.
6. **Saved queries UI**: Save dialog, saved queries list, load into editor.
7. **Query history**: Replace in-memory history with SQLite-backed. History panel in UI.
8. **Query cancellation**: `QueryWithContext` on client, cancel endpoint, cancel button UX.
9. **JSONB viewer**: Detect JSON cells, render tree viewer in CellDetail.
10. **SQL autocomplete**: Custom Monaco completion provider reading from TanStack Query cache.
11. **AI query generation**: `pkg/ai/`, settings UI, generate modal.
12. **Team shared queries**: Export/import `.pgweb/queries/*.sql` files.
13. **Polish**: Keyboard shortcuts, context menus, status bar, table/view info panels, export buttons.
