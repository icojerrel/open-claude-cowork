# CLAUDE.md — Open Claude Cowork

This file provides guidance for AI assistants (Claude Code, etc.) working in this repository.

---

## Project Overview

**Open Claude Cowork** is a desktop chat application built with Electron that integrates multiple AI providers (Claude Agent SDK and Opencode SDK) alongside 500+ external tools via Composio's Tool Router and MCP (Model Context Protocol).

Key capabilities:
- Multi-provider AI support (Claude and Opencode models)
- Real-time streaming responses via Server-Sent Events (SSE)
- Tool call visualization in a progress sidebar
- Persistent multi-session chat history (localStorage)
- Composio tool access (Web search, file operations, and more)

---

## Architecture Overview

```
open-claude-cowork/
├── main.js              # Electron main process — creates BrowserWindow, lifecycle management
├── preload.js           # Electron IPC bridge — exposes electronAPI to renderer (secure contextIsolation)
├── renderer/            # Electron renderer process (frontend UI)
│   ├── index.html       # Single-page chat interface
│   ├── renderer.js      # All frontend logic (~1,250 lines)
│   └── style.css        # Vanilla CSS styles (~1,640 lines)
└── server/              # Express backend
    ├── server.js         # API endpoints: /api/chat (SSE), /api/providers, /api/health
    ├── opencode.json     # Auto-generated MCP config (do not manually edit; created at runtime)
    └── providers/        # Pluggable AI provider implementations
        ├── index.js          # Provider factory and registry
        ├── base-provider.js  # Abstract base class with session management interface
        ├── claude-provider.js    # Claude Agent SDK implementation
        └── opencode-provider.js  # Opencode SDK implementation
```

### Communication Flow

```
[Renderer UI] → IPC (preload.js) → [Express :3001]
                                         │
                          ┌──────────────┴──────────────┐
                          ▼                              ▼
                  ClaudeProvider               OpencodeProvider
             (Anthropic Agent SDK)           (Opencode SDK + MCP)
                          │                              │
                          └──────────── Composio Tool Router (MCP)
```

- The Electron renderer communicates with the Express server over HTTP on port 3001.
- The backend streams responses as SSE events.
- Both providers share the `BaseProvider` interface with session management.

---

## Running the Application

### Prerequisites
- Node.js (v18+)
- A `.env` file at the project root (copy from `.env.example`)

### Environment Variables

```env
ANTHROPIC_API_KEY=your-anthropic-api-key
COMPOSIO_API_KEY=your-composio-api-key
OPENCODE_API_KEY=your-opencode-api-key     # optional
OPENCODE_HOSTNAME=127.0.0.1                # optional, defaults to 127.0.0.1
OPENCODE_PORT=4096                         # optional, defaults to 4096
```

### Installation

```bash
# Install root dependencies
npm install

# Install server dependencies
cd server && npm install && cd ..
```

### Running (requires two terminals)

```bash
# Terminal 1 — backend Express server (port 3001)
cd server && npm start

# Terminal 2 — Electron desktop app
npm start
```

### Development Mode (live reload)

```bash
# Terminal 1
cd server && npm run dev

# Terminal 2
npm run dev
```

### Automated Setup

```bash
bash setup.sh   # Handles Composio auth, .env creation, and npm installs
```

---

## Key Files and Their Responsibilities

### `main.js`
- Creates the Electron `BrowserWindow` (1200×800)
- Enforces security: `nodeIntegration: false`, `contextIsolation: true`
- Loads `renderer/index.html`
- Prevents navigation to external URLs (opens in system browser instead)
- Enables `electron-reload` in development

### `preload.js`
- The only safe bridge between renderer and Node.js/backend
- Exposes `window.electronAPI` with:
  - `sendMessage(message, chatId, provider, model)` → POSTs to `/api/chat`, returns SSE `ReadableStream`
  - `getProviders()` → GETs `/api/providers`

### `server/server.js`
- `POST /api/chat` — Main endpoint. Accepts `{ message, chatId, provider, model }`, streams SSE
  - Creates a Composio session if one doesn't exist for the chat
  - Writes `server/opencode.json` with MCP URL and auth headers
  - Limits to 20 agentic turns. Allowed tools: `Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch, TodoWrite`
- `GET /api/providers` — Returns list of providers and which is default
- `GET /api/health` — Returns server status and provider availability

### `server/providers/base-provider.js`
- Defines the contract all providers must implement:
  - `async *query({ message, chatId, options })` — async generator that yields SSE event objects
  - `getSession(chatId)` / `setSession(chatId, session)` — session persistence per chat
  - `async initialize()` / `async cleanup()`

### `server/providers/claude-provider.js`
- Uses `@anthropic-ai/claude-agent-sdk`'s `query()` function
- Streams `text`, `tool_use`, and system events
- Captures `session_id` from `init` system message for resumption
- Normalized output: `{ type: 'text'|'tool_use'|'tool_result', content, provider: 'claude' }`

### `server/providers/opencode-provider.js`
- Uses `@opencode-ai/sdk` with event-based streaming
- Handles reasoning parts, tool invocations, tool results
- Manages Opencode server lifecycle (creates or connects to existing)
- Converts MCP config from Claude format to Opencode format

### `renderer/renderer.js`
- All frontend state and UI logic in a single file
- Key state: `allChats`, `currentChatId`, `selectedProvider`, `selectedModel`, `todos`, `toolCalls`
- Chat state is persisted in `localStorage` as JSON
- Streaming via `fetch` + `ReadableStream` + `TextDecoder`
- Markdown rendered with Marked.js (loaded from CDN)

---

## Code Conventions

### Module System
- **`server/`** uses ES Modules (`import`/`export`, `"type": "module"` in package.json)
- **Root** (Electron main/preload) uses CommonJS (`require`/`module.exports`)
- **Renderer** uses plain browser JS (`<script>` tags, global scope)

### Naming
- **Functions/variables:** `camelCase`
- **Classes:** `PascalCase` (e.g., `ClaudeProvider`, `BaseProvider`)
- **CSS classes:** `kebab-case` (e.g., `.chat-view`, `.user-message`)
- **Environment variables:** `SCREAMING_SNAKE_CASE`

### Logging
- Use prefixed console logs for traceability:
  - `[Server]`, `[Claude]`, `[Opencode]`, `[PRELOAD]`
- Keep logs informative but not excessive in production paths

### Error Handling
- Providers: wrap streaming in `try/catch`, yield error events back to SSE stream
- Server: catch unhandled errors, send SSE `error` type event
- Frontend: catch fetch errors, display inline error messages

### Provider Pattern
When adding a new provider:
1. Create `server/providers/my-provider.js` extending `BaseProvider`
2. Implement `async *query()` yielding `{ type, content, ... }` objects
3. Register in `server/providers/index.js`'s `providerRegistry`
4. Add model list to `providerModels` in `renderer/renderer.js`
5. Update model dropdown in `renderer/index.html` if needed

---

## SSE Event Format

The `/api/chat` endpoint streams SSE with JSON payloads:

```
data: {"type":"text","content":"Hello, ..."}
data: {"type":"tool_use","name":"Bash","input":{"command":"ls"}}
data: {"type":"tool_result","content":"file1.txt\nfile2.txt"}
data: {"type":"done"}
data: {"type":"error","content":"Error message"}
```

The frontend parses each `data:` line, JSON-parses the payload, and dispatches to UI handlers.

---

## UI Design System

CSS custom properties (defined in `style.css`):

```css
--bg-cream: #f5f5f0        /* App background */
--bg-white: #ffffff        /* Content areas */
--text-primary: #1a1a1a    /* Main text */
--text-secondary: #6b6b6b  /* Muted text */
--accent-coral: #c4917b    /* Interactive accent */
--user-bubble: #e8e8e3     /* User message bubbles */
```

Fonts:
- **Sans-serif:** `Inter`, `-apple-system` (body text, UI)
- **Serif:** `EB Garamond` (display headings)

Layout: Flexbox, full viewport height (`100vh`), three-panel (left sidebar | main | right sidebar).

---

## Data Persistence

No server-side database. All state lives in the client:

| Key | Type | Contents |
|-----|------|----------|
| `allChats` | JSON array | All chat objects with messages, todos, tool calls |
| `currentChatId` | string | ID of the currently visible chat |
| `selectedProvider` | string | `'claude'` or `'opencode'` |
| `selectedModel` | string | Model identifier |

**Chat object shape:**
```js
{
  id: string,
  title: string,
  messages: [{ class: string, content: string }],
  todos: Array,
  toolCalls: Array,
  provider: string,
  model: string,
  updatedAt: number   // timestamp
}
```

Provider sessions (SDK-level) are stored in-memory (`Map`) on the server and are lost on server restart.

---

## Supported Models

### Claude Provider (via Anthropic Agent SDK)
| Model ID | Label |
|----------|-------|
| `claude-opus-4-5-20250514` | Opus 4.5 |
| `claude-sonnet-4-5-20250514` | Sonnet 4.5 *(default)* |
| `claude-haiku-4-5-20250514` | Haiku 4.5 |

### Opencode Provider
| Model ID | Label |
|----------|-------|
| `opencode/big-pickle` | Big Pickle *(default)* |
| `opencode/gpt-5-nano` | GPT-5 Nano |
| `opencode/glm-4.7-free` | GLM 4.7 Free |
| `opencode/grok-code` | Grok Code |
| `opencode/minimax-m2.1-free` | MiniMax M2.1 Free |

---

## Testing

No test suite is currently implemented. `npm test` in the root returns a placeholder error.

When adding tests:
- Place them in a `tests/` or `__tests__/` directory
- Use a standard framework like Jest or Vitest (not yet configured)
- Backend tests should mock the provider `query()` generators
- Frontend tests would require jsdom or Playwright

---

## Security Notes

- Electron `contextIsolation: true` + `nodeIntegration: false` is enforced — do not weaken this
- All IPC communication goes through the typed `preload.js` `electronAPI` surface
- API keys are loaded from `.env` only; never hardcode secrets
- CORS is open in development; restrict to known origins in any production deployment
- External URL navigation is intercepted and opened in the system browser, not in Electron

---

## Common Tasks

### Add a new AI model to the Claude provider
Edit `providerModels.claude` array in `renderer/renderer.js`.

### Add a new tool to the allowed list
Edit the `allowedTools` array in `server/server.js` inside the `POST /api/chat` handler.

### Change the default port
Set `PORT` environment variable (defaults to `3001`).

### Inspect SSE streaming
Open DevTools → Network tab → filter for `api/chat` → click the request → EventStream tab.

### Clear all chat history
In the browser DevTools Console: `localStorage.clear(); location.reload();`

### Reset provider sessions (without restarting)
Restart the Express server (`server/`). Sessions are in-memory and will reinitialize on next request.
