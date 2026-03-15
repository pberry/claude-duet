# Plan: Port claude-duet to GitHub Copilot CLI

## Overview

`claude-duet` is a real-time pair programming tool that wraps **Claude Code** in headless mode and enables two developers to share one AI session. This document outlines what it would take to port that functionality to **GitHub Copilot CLI**, producing a tool tentatively called `copilot-duet`.

The collaboration infrastructure (WebRTC P2P, WebSocket relay, E2E encryption, terminal UI, approval workflow) is largely AI-agnostic and can be reused. The main work is replacing the Claude Code subprocess with a GitHub Copilot backend.

---

## 1. Understanding the Target: GitHub Copilot CLI

GitHub Copilot CLI exposes AI capabilities in two ways relevant to this port:

### 1a. `gh copilot` Extension Commands
```bash
gh copilot suggest "<natural language>"   # shell command suggestion
gh copilot explain "<shell command>"      # explain a command
```
These are high-level, stateless commands with no streaming or tool-use API surface. **Not suitable** as the primary AI backend for duet-style interaction.

### 1b. GitHub Copilot Chat API (REST + SSE)
The Copilot Chat API (`https://api.githubcopilot.com/chat/completions`) is an OpenAI-compatible endpoint authenticated via GitHub OAuth. It supports:
- Streaming responses (SSE)
- Multi-turn conversation history
- Function/tool calling (OpenAI-style)
- Skill invocation (repository context, code search)

This is the **correct API surface** to build against.

### 1c. Distribution as a `gh` Extension
The ported tool should be distributed as a `gh` CLI extension (`gh copilot-duet`) using the `gh extension` mechanism. This provides:
- Automatic GitHub OAuth token access via `gh auth token`
- Familiar install path for Copilot users: `gh extension install <repo>`
- Consistent branding with the GitHub ecosystem

---

## 2. Component Mapping

| claude-duet component | Role | Port strategy |
|---|---|---|
| `src/claude.ts` | Spawns Claude Code subprocess, parses NDJSON stream | **Replace** — new `src/copilot.ts` calling Copilot Chat API via SSE |
| `src/permissions.ts` | HTTP hook server for Claude tool approval | **Replace** — adapt to function-calling approval flow |
| `src/history.ts` | Parses Claude Code JSONL session files | **Replace** — maintain in-memory conversation array passed to API |
| `src/server.ts` | WebSocket server (host) | **Reuse as-is** |
| `src/client.ts` | WebSocket client (guest) | **Reuse as-is** |
| `src/peer.ts` | WebRTC P2P data channel | **Reuse as-is** |
| `src/crypto.ts` | NaCl E2E encryption | **Reuse as-is** |
| `src/protocol.ts` | Message type definitions | **Reuse, minor additions** |
| `src/router.ts` | Routes messages between host/guest/AI | **Reuse, minor changes** |
| `src/ui.ts` | Terminal UI (raw mode, ghost text, indicators) | **Reuse, update AI-specific labels** |
| `src/wizard.ts` | Interactive setup wizard | **Reuse, update copy** |
| `src/session.ts` | Session code + password generation | **Reuse as-is** |
| `src/lifecycle.ts` | Session statistics (turns, cost, duration) | **Reuse, adapt cost field** |
| `src/config.ts` | User/project config | **Reuse, add Copilot-specific keys** |
| `src/commands/host.ts` | Host session startup | **Reuse, update AI init** |
| `src/commands/join.ts` | Join existing session | **Reuse as-is** |
| `src/index.ts` | CLI entry point (Commander.js) | **Reuse, rename binary** |

**Summary: ~70% of the codebase can be reused directly. The main new work is `src/copilot.ts` and adapting `src/permissions.ts`.**

---

## 3. Key Technical Differences

### 3.1 AI Process vs. API Call

**Claude Code (current):**
```
claude -p --output-format stream-json --permission-prompt-tool <hook-url>
```
- Long-running child process with persistent session state
- NDJSON stream: `{"type":"text","text":"..."}`, `{"type":"tool_use",...}`, etc.
- File-based session history (JSONL) for resumption
- HTTP hook server for tool-approval callbacks

**GitHub Copilot (target):**
```
POST https://api.githubcopilot.com/chat/completions
Authorization: Bearer <gh-auth-token>
```
- Stateless REST API — conversation history passed in each request
- SSE stream: OpenAI-compatible `data: {"choices":[{"delta":{"content":"..."}}]}`
- Function calling for tool use (JSON schema definitions sent with request)
- No built-in file-system tool execution — must be implemented in-process

### 3.2 Tool Execution

Claude Code executes file system tools (Edit, Write, Read, Bash, Glob, Grep) natively as part of the Claude Code process. Copilot does not — it only returns function call JSON describing what to do.

The ported implementation must:
1. Define a tool schema for each capability (read file, write file, run bash, etc.)
2. Send the schema to the Copilot API with each request
3. Execute tool calls locally when the API returns a `tool_calls` delta
4. Feed the result back as a `tool` role message in the next API call
5. Loop until the model produces a final text response (no pending tool calls)

### 3.3 Authentication

**Claude Code:** Uses `ANTHROPIC_API_KEY` environment variable.
**Copilot Chat API:** Uses GitHub OAuth. The `gh` CLI manages this token — `gh auth token` returns the current token, no extra setup needed for users who have `gh` installed and logged in.

### 3.4 Session History / Resumption

**Claude Code:** Session history lives in `~/.claude/projects/<hash>/<session-id>.jsonl`. `src/history.ts` reads and replays this file.

**Copilot:** No server-side session storage — history must be kept in memory as a `messages[]` array (OpenAI chat format) and passed with every request. For session resumption, serialize/deserialize this array to a local JSON file (e.g., `~/.copilot-duet/sessions/<session-id>.json`).

### 3.5 Streaming Format Mapping

```
Claude Code NDJSON          →   Copilot SSE delta
─────────────────────────────────────────────────
{"type":"text","text":"…"}  →   delta.content (string)
{"type":"tool_use",…}       →   delta.tool_calls[0] (accumulate)
{"type":"tool_result",…}    →   synthetic "tool" role message sent back
{"type":"turn_complete",…}  →   stream ends (finish_reason: "stop")
```

---

## 4. New Component: `src/copilot.ts`

This replaces `src/claude.ts`. It must:

1. **Authenticate**: Call `gh auth token` once at startup to get the OAuth token.
2. **Maintain conversation history**: Keep a `messages: ChatMessage[]` array in memory, initialized with a system prompt.
3. **Send prompts**: POST to the Copilot Chat API with:
   - Full conversation history
   - Tool schemas for file/shell capabilities
   - `stream: true`
4. **Parse SSE stream**: Handle `data:` lines, accumulate `delta.content` and `delta.tool_calls`.
5. **Execute tool calls**: When a tool call is complete, run the corresponding local function (read file, write file, run bash command, etc.) and append a `tool` role message.
6. **Loop**: Re-POST with the updated history until the model produces a final response with no pending tool calls.
7. **Emit events**: Emit the same events as the current `claude.ts` (`stream_chunk`, `tool_use`, `tool_result`, `turn_complete`) so the rest of the system (router, UI) needs no changes.

```typescript
// src/copilot.ts — key interface (mirrors claude.ts)
import { EventEmitter } from 'events';

export class CopilotSession extends EventEmitter {
  constructor(options: CopilotSessionOptions) { ... }
  async sendPrompt(prompt: string): Promise<void> { ... }
  async abort(): Promise<void> { ... }
}

// Events emitted (same as claude.ts):
// 'stream_chunk'   — { text: string }
// 'tool_use'       — { id, name, input }
// 'tool_result'    — { tool_use_id, content, is_error }
// 'turn_complete'  — { cost_usd, duration_ms }
// 'error'          — Error
```

---

## 5. Adapted Component: `src/permissions.ts`

**Current design:** An HTTP server that Claude Code calls back on to ask "may I run this tool?" The host (or guest) sees a prompt and approves/denies.

**Copilot design:** Tool approval happens in-process inside `copilot.ts` before the tool is executed. The same approval UX (host sees tool name + args, approves or denies) is preserved — the HTTP hook is simply replaced by an async callback:

```typescript
// Option type injected into CopilotSession
type ApprovalCallback = (toolName: string, args: unknown) => Promise<'allow' | 'deny'>;
```

When running in `interactive` permission mode, the router/UI intercepts tool calls and asks the host for approval (same as today, but via an in-process event rather than HTTP).

---

## 6. Tool Schema Design

The following tools should be defined in the Copilot request to match Claude Code's capabilities:

| Tool name | Description | Inputs |
|---|---|---|
| `read_file` | Read file contents | `path: string`, `offset?: number`, `limit?: number` |
| `write_file` | Write/overwrite a file | `path: string`, `content: string` |
| `edit_file` | Targeted string replacement | `path: string`, `old_string: string`, `new_string: string` |
| `bash` | Execute a shell command | `command: string`, `timeout?: number` |
| `glob` | Find files by pattern | `pattern: string`, `path?: string` |
| `grep` | Search file contents | `pattern: string`, `path?: string`, `glob?: string` |
| `list_directory` | List directory contents | `path: string` |

These map 1:1 to the tools Claude Code exposes. The function implementations live in `src/tools.ts` (new file).

---

## 7. New `src/tools.ts`

Extracted tool implementations that are called when Copilot returns a `tool_calls` response:

```typescript
export const tools: Record<string, (args: unknown) => Promise<string>> = {
  read_file: async ({ path, offset, limit }) => { ... },
  write_file: async ({ path, content }) => { ... },
  edit_file: async ({ path, old_string, new_string }) => { ... },
  bash: async ({ command, timeout }) => { ... },
  glob: async ({ pattern, path }) => { ... },
  grep: async ({ pattern, path, glob }) => { ... },
  list_directory: async ({ path }) => { ... },
};
```

---

## 8. Updated Config Keys

Add to `src/config.ts` / `~/.config/copilot-duet/config.json`:

```json
{
  "name": "Alice",
  "permissionMode": "interactive",
  "copilotModel": "gpt-4o",
  "copilotApiUrl": "https://api.githubcopilot.com/chat/completions",
  "systemPrompt": "You are a helpful pair programming assistant...",
  "port": 7891,
  "relay": null
}
```

---

## 9. Package & Distribution Changes

### `package.json`
```json
{
  "name": "copilot-duet",
  "bin": { "copilot-duet": "dist/index.js" },
  "peerDependencies": {
    "gh": ">=2.0.0"
  }
}
```

Remove peer dependency on `@anthropic-ai/claude-code`.
Add dependency on `eventsource` or use `fetch` with SSE parsing for the Copilot API stream.

### `gh` Extension Support
Add a `gh-copilot-duet` wrapper script so users can run `gh copilot-duet host` directly:
```bash
#!/usr/bin/env bash
exec node "$(dirname "$0")/dist/index.js" "$@"
```
Install via: `gh extension install <org>/copilot-duet`

---

## 10. Implementation Steps

### Phase 1 — Scaffold & Auth (1–2 days)
1. Fork/copy repo, rename package to `copilot-duet`.
2. Remove `@anthropic-ai/claude-code` peer dep; add SSE fetch utility.
3. Implement `getGitHubToken()` using `gh auth token` subprocess call.
4. Stub out `src/copilot.ts` with the event emitter interface.
5. Verify token retrieval works and the Copilot Chat API accepts requests.

### Phase 2 — Core AI Loop (2–3 days)
6. Implement SSE stream parsing in `src/copilot.ts`.
7. Map SSE deltas to `stream_chunk` / `turn_complete` events.
8. Wire up basic single-turn prompt → response flow with no tools.
9. Implement in-memory conversation history and multi-turn continuity.
10. Verify the UI and router work end-to-end with the new backend.

### Phase 3 — Tool Use (2–3 days)
11. Create `src/tools.ts` with all tool implementations.
12. Build Copilot function schemas from tool definitions.
13. Implement the tool-call loop in `src/copilot.ts` (call → execute → feed back → continue).
14. Emit `tool_use` / `tool_result` events to keep the UI's tool visualization working.

### Phase 4 — Permissions & Approval (1 day)
15. Replace HTTP hook server with in-process `ApprovalCallback`.
16. Wire approval callback into the interactive permission flow.
17. Test host-approval and auto-approval modes.

### Phase 5 — Session History & Resumption (1 day)
18. Implement `src/history.ts` replacement: serialize/deserialize `messages[]` to JSON file.
19. Add session file path selection to the setup wizard.
20. Verify late-joining guests receive history replay correctly.

### Phase 6 — Polish & Testing (2 days)
21. Update all UI copy: "Claude" → "Copilot", update command descriptions.
22. Update README and docs for the new tool.
23. Port existing tests, mocking the Copilot API instead of the Claude subprocess.
24. Manual integration testing: full host+guest session with tool use.
25. Add `gh` extension manifest and test `gh extension install`.

---

## 11. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Copilot Chat API access may require GitHub Copilot Business/Enterprise | Blocks development | Test with personal Copilot subscription; document requirement |
| Copilot API rate limits or latency | Poor UX for streaming | Implement backpressure; show spinner while waiting |
| Function calling quality vs. Claude's native tool execution | Worse file editing accuracy | Tune system prompt; add retries on malformed tool call JSON |
| No persistent server-side session → resumption is best-effort | Minor UX gap | Persist messages to local JSON; clearly document limitation |
| `gh auth token` unavailable (user not logged in) | Hard failure at startup | Clear error message with `gh auth login` instructions |
| Copilot model doesn't support agentic tool loops as well as Claude | Feature parity gap | Start with GPT-4o; allow model to be configured; document differences |

---

## 12. Out of Scope

- Porting the relay server (`src/relay-server.ts`) — no changes needed.
- Changing the WebRTC/WebSocket/crypto stack — reused as-is.
- Supporting both Claude and Copilot backends simultaneously — single backend per install.
- Accessing GitHub-specific Copilot skills (code search, PR context) — future enhancement.
