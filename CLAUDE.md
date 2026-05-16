# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

UnrealClaude is an **Unreal Engine 5.7 Editor plugin** (C++20, Editor-only module, `LoadingPhase: PostEngineInit`) that shells out to the `claude` CLI to provide AI coding assistance directly inside the editor. It also embeds a Node.js MCP HTTP server (port 3000) that exposes 20+ tools for manipulating actors, Blueprints, levels, assets, and animations programmatically.

The repo contains two components:
- `UnrealClaude/` — the UE5.7 C++ plugin (99 % C++)
- `UnrealClaude/Resources/mcp-bridge/` — a Git submodule pointing to `github.com/Natfii/ue5-mcp-bridge` (Node.js/JavaScript, Vitest test suite)

---

## Build Commands

### Plugin (UE5.7 — no in-tree compiler, use RunUAT)

**Windows**
```bash
Engine\Build\BatchFiles\RunUAT.bat BuildPlugin \
  -Plugin="PATH\TO\UnrealClaude\UnrealClaude\UnrealClaude.uplugin" \
  -Package="OUTPUT\PATH" \
  -TargetPlatforms=Win64
```

**Linux**
```bash
Engine/Build/BatchFiles/RunUAT.sh BuildPlugin \
  -Plugin="/path/to/UnrealClaude/UnrealClaude/UnrealClaude.uplugin" \
  -Package="/output/path" \
  -TargetPlatforms=Linux
```

**macOS**
```bash
Engine/Build/BatchFiles/RunUAT.sh BuildPlugin \
  -Plugin="/path/to/UnrealClaude/UnrealClaude/UnrealClaude.uplugin" \
  -Package="/output/path" \
  -TargetPlatforms=Mac
```

Live Coding (hot-reload during editor session) is supported on Windows only; `LiveCoding` is conditionally linked in `UnrealClaude.Build.cs`.

### MCP Bridge (Node.js submodule)

```bash
cd UnrealClaude/Resources/mcp-bridge
npm install        # required before first use and after pulling changes
npm test           # run the 87-test Vitest suite (mocks the Unreal HTTP server)
npm run test:watch
npm run test:coverage
```

If the submodule directory is empty after cloning:
```bash
git submodule update --init
```

### Verify Claude CLI (runtime prerequisite)

```bash
claude --version
claude -p "Hello"   # quick smoke test
```

---

## Architecture

### C++ Plugin (`UnrealClaude/Source/UnrealClaude/`)

| Layer | Key files | Responsibility |
|---|---|---|
| **Module** | `FUnrealClaudeModule` (`UnrealClaudeModule.cpp/.h`) | `IModuleInterface` entry point. Registers Slate tab (`ClaudeAssistant`), toolbar/menu entries, and starts/stops the MCP HTTP server on port 3000. |
| **Subsystem** | `FClaudeCodeSubsystem` (`ClaudeSubsystem.cpp/.h`) | Singleton that orchestrates prompt building, context injection, and session management. All UI/MCP code calls `FClaudeCodeSubsystem::Get().SendPrompt(...)`. |
| **Runner** | `FClaudeCodeRunner` / `IClaudeRunner` (`ClaudeCodeRunner.cpp/.h`) | Shells out to `claude -p --skip-permissions --append-system-prompt ...` as an async subprocess. Streams NDJSON back through `FOnClaudeStreamEvent`. |
| **Session** | `FClaudeSessionManager` | Saves/loads conversation history (max 50 exchanges) from `Saved/UnrealClaude/`. Up to 10 exchanges are prepended to each prompt. |
| **Context** | `FProjectContextManager` (`ProjectContext.cpp/.h`) | Scans source modules, enabled plugins, and recent assets at startup; formats them into the system prompt. |
| **Script** | `FScriptExecutionManager` (`ScriptExecutionManager.cpp/.h`) | Handles `execute_script` MCP tool (C++/Python/console). Drives Live Coding compile-and-run on Windows. |
| **MCP server** | `FUnrealClaudeMCPServer` (`MCP/UnrealClaudeMCPServer.cpp/.h`) | UE `HTTPServer` listener on port 3000. Routes `/mcp/*` requests to registered tool handlers, all dispatched on the game thread via `GameThreadTimeoutMs = 30 000 ms`. |
| **UI** | `SClaudeEditorWidget` (`ClaudeEditorWidget.cpp/.h`) | Slate widget docked in the `ClaudeAssistant` tab. Renders streaming responses, tool-call groups, and code blocks. Handles clipboard image attachment (max 5 images, 4.5 MB each). |
| **Commands** | `FUnrealClaudeCommands` | UI command bindings: `Ctrl+Shift+C` (open panel), `Ctrl+Alt+C` (quick-ask popup). |
| **Constants** | `UnrealClaudeConstants.h` | Central header for all magic numbers (buffer sizes, timeouts, validation limits, MCP port, etc.). Never hardcode these values elsewhere. |

Source layout:
```
UnrealClaude/Source/UnrealClaude/
├── Public/          # Headers exported by the module
└── Private/
    ├── MCP/         # HTTP server + all tool handler implementations
    └── *.cpp
```

### MCP Bridge (`Resources/mcp-bridge/`, Node.js submodule)

Implements stdio-transport MCP server that Claude Code (or any MCP client) talks to. Forwards tool calls as HTTP requests to `http://localhost:3000` (the C++ plugin's server). Key env vars:

| Variable | Default | Purpose |
|---|---|---|
| `UNREAL_MCP_URL` | `http://localhost:3000` | Target HTTP server |
| `MCP_REQUEST_TIMEOUT_MS` | `30000` | Per-request timeout |
| `INJECT_CONTEXT` | `false` | Auto-inject UE5.7 API docs into responses |
| `DEBUG` | — | Verbose logging |

The bridge includes a **dynamic context loader** (`unreal_get_ue_context`) with built-in UE5.7 API documentation across nine categories: `animation`, `blueprint`, `slate`, `actor`, `assets`, `replication`, `enhanced_input`, `character`, `material`. Always prefer this over guessing API shapes.

---

## Key Conventions

### UE5.7 C++ Conventions (enforced by the existing system prompt)

- Prefix types: `F` structs, `U` UObject-derived, `A` Actor-derived, `E` enums, `I` interfaces
- Use `TObjectPtr<>` for object references in headers (not raw `U*` pointers)
- Forward-declare in `.h`, include in `.cpp`
- Expose Blueprint functions with `UFUNCTION(BlueprintCallable)` / `BlueprintPure`
- `GENERATED_BODY()` is required in all `UCLASS`/`USTRUCT` declarations
- Always specify the correct `#include` path; do not rely on transitive includes

### Allowed Claude Tools (runtime)

By default, `ClaudeSubsystem.cpp` passes:
```cpp
Config.AllowedTools = { TEXT("Read"), TEXT("Write"), TEXT("Edit"), TEXT("Grep"), TEXT("Glob"), TEXT("Bash") };
```
To restrict to read-only, change this list. Do not change it without understanding that `execute_script` and Blueprint tools require `Bash` or `Write`.

### MCP Tool Priority

Prefer dedicated MCP tools over `execute_script`. Order of preference:
1. Actor/level/asset/Blueprint/input/character/material tools
2. `run_console_command` for ad-hoc editor commands
3. `execute_script` only when no dedicated tool exists

The `open` console command is blocked for security — use `open_level` instead.

### Input Validation

All MCP handler inputs are validated against constants in `MCPValidation` namespace (`UnrealClaudeConstants.h`). The `DangerousChars` set (`<>|&;` `` ` ``$(){}[]!*?~`) must never appear in actor names, class paths, or property paths.

### Session Persistence

Conversations persist across editor sessions in `Saved/UnrealClaude/`. The history window sent to Claude is capped at `MaxHistoryInPrompt = 10` exchanges to keep token budgets bounded. The in-memory store caps at `MaxHistorySize = 50`.

### Logging

All plugin log output uses the `LogUnrealClaude` category. Use `UE_LOG(LogUnrealClaude, ...)` — do not create new log categories.

### Project-Specific Context (`CLAUDE.md` in UE projects)

When the plugin is installed in a UE project, users can place a `CLAUDE.md` in the project root. `FClaudeCodeSubsystem` reads this file and appends it as `CustomSystemPrompt`. This is the correct place for project-specific architecture notes (not this file).

---

## Troubleshooting Reference

| Symptom | Cause / Fix |
|---|---|
| `Claude CLI not found` | `npm install -g @anthropic-ai/claude-code`, then restart editor |
| MCP tools missing from Claude's function list | Run `npm install` in `Resources/mcp-bridge/`, restart editor |
| `curl http://localhost:3000/mcp/status` fails | Port 3000 busy, or `StartMCPServer()` failed — check `LogUnrealClaude` output |
| Slow responses (>3 min) | Too many global Claude Code plugins injecting context (Superpowers, context7, etc.) |
| Plugin won't compile | Must be UE 5.7.x — not compatible with other engine versions |
| Windows tool issues | Use Claude Code 2.1.52 or check 2.1.71+ compatibility notes |
