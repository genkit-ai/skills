# Genkit Documentation & CLI

This reference lists common tasks and workflows using the `genkit` CLI. For
authoritative command details, always run `genkit --help` or
`genkit <command> --help`.

- [Prerequisites:](#prerequisites): Lines 16-21
- [Documentation](#documentation): Lines 23-30
- [Development Workflow (recommended)](#development-workflow-recommended): Lines 32-68
- [Flows, Agents, Models, and Actions](#flows-agents-models-and-actions): Lines 70-115
- [Tracing and Logs](#tracing-and-logs): Lines 117-138
- [CLI Command Migration (1.x to 2.0)](#cli-command-migration-1x-to-20): Lines 140-150

---

## Prerequisites:

Ensure that the CLI is on `genkit-cli` version >= 1.29.0. If not, or if an older
version (1.x < 1.29.0) is present, update the Genkit CLI version. Alternatively,
to run commands with a specific version or without global installation, prefix
them with `npx -y genkit-cli@^1.29.0`.

## Documentation

-   **Search docs**: `genkit docs search <query> [language]`
    -   Example: `genkit docs search "streaming"`
    -   Example: `genkit docs search "rag retrieval"`
-   **Read doc**: `genkit docs view <path>`
    -   Example: `genkit docs view js/overview.md`
-   **List docs**: `genkit docs list [language]`

## Development Workflow (recommended)

`genkit start` unintrusively wraps any Node.js program that uses the Genkit
library, running it unchanged while capturing traces from every Genkit action so
you can prove tools were actually called and inspect model I/O from the
terminal, even for headless checks. It forwards stdio, so interactive CLI tools
that rely on stdin/stdout work without issues. Running your app directly
(`node`/`tsx`/`npm start`) skips trace capture, so you're debugging blind.

**Primary pattern (default):** prefix `genkit start --` to your normal run
command. This collects telemetry from any Genkit code your program runs, whether
triggered from the dev UI, your own web server/web UI, or a plain script:

-   **Node.js (TypeScript)**:
    ```bash
    genkit start -- npx tsx --watch src/index.ts
    ```
-   **Next.js**:
    ```bash
    genkit start -- npx next dev
    ```
-   **Without the Dev UI** (still a persistent server):
    ```bash
    genkit start --noui -- npx tsx src/index.ts
    ```

`genkit start` runs until you stop it with Ctrl+C. That is expected and correct
for the common cases: a server your web/mobile app calls, or an interactive CLI
you exit yourself. `--noui` only drops the Dev UI; it is **not** a one-shot
command and will not exit on its own. Do **not** use `genkit start` as a
blocking step in automated/non-interactive contexts; use `flow run` or
`agent run` (below) for that.

For non-interactive/agent/CI use, add the global `--non-interactive` flag before
`--` so the CLI uses defaults and never blocks on a prompt (e.g. the first-run
analytics notice), e.g.
`genkit flow run myFlow '<input>' --non-interactive -- npx tsx src/index.ts`.

## Flows, Agents, Models, and Actions

All runtime-backed commands accept an optional trailing `-- <run cmd>` to spin
up an ephemeral runtime for that invocation (otherwise they connect to an
already-running `genkit start` runtime). Data commands support `--json` (full
JSON on stdout) and `--fields <a,b>` to project specific fields (run
`genkit <cmd> --help` to see available `JSON FIELDS`). On `run` commands,
`--stream` cannot be combined with `--json`.

-   **Flows**:
    -   `genkit flow list [-- <run cmd>]` — list registered flows.
    -   `genkit flow view <name> [-- <run cmd>]` — inspect flow metadata and
        schemas.
    -   `genkit flow run <flowName> [data] [-- <run cmd>]` — run a flow once,
        print `Result:` and `Trace ID:`, then exit. Always pass input JSON
        explicitly: `flow run` sends `undefined` when omitted and does **not**
        fall back to a schema `.default()`.
    -   **Simple Input**:
        ```bash
        genkit flow run tellJoke '"chicken"' -- npx tsx src/index.ts
        ```
    -   **Object Input**:
        ```bash
        genkit flow run generateStory '{"subject": "robot", "genre": "sci-fi"}' -- npx tsx src/index.ts
        ```
-   **Agents**:
    -   `genkit agent list [-- <run cmd>]` — list registered agents.
    -   `genkit agent view <name> [-- <run cmd>]` — inspect agent metadata and
        schemas.
    -   `genkit agent run <name> [data] [-- <run cmd>]` — run an agent with
        `-p`/`--prompt <text>` (or a raw JSON `AgentInput` payload), plus
        `--session-id <id>`, `--snapshot-id <id>`, or `--state <JSON>`:
        ```bash
        genkit agent run supportAgent --prompt "What is my order status?" -- npx tsx src/index.ts
        genkit agent run supportAgent -p "Follow up" --session-id sess_123 -- npx tsx src/index.ts
        ```
-   **Models**:
    -   `genkit model list [-- <run cmd>]` — list registered models.
    -   `genkit model view <name> [-- <run cmd>]` — inspect model capabilities
        and config schema.
-   **Any Action**:
    -   `genkit action list [-- <run cmd>]` — list registered actions.
    -   `genkit action view <key> [-- <run cmd>]` — inspect an action by key
        (e.g. `/flow/myFlow`).
    -   `genkit action run <key> [data] [-- <run cmd>]` — run any action by key
        (e.g. `/tool/myTool`).

## Tracing and Logs

-   **View a trace**: `genkit trace view <traceId>`
    -   Retrieves detailed information for a specific trace by its ID (including
        `sessionId` when present). Useful for debugging failed model calls,
        inspecting tool execution, or analyzing inputs and outputs.
    -   **Machine-readable output**: add `--json` (and optionally
        `--fields <a,b>`, e.g.
        `genkit trace view <traceId> --json --fields
        traceId,sessionId,displayName`)
        to get clean JSON you can pipe into `jq` or other parsers.
-   **List traces**: `genkit trace list [options]`
    -   Lists recent traces (includes `sessionId` when present). Supports
        `--limit`, `--status`, `--type`, `--name`, `--session-id <sessionId>`,
        `--json`, and `--fields`.
-   **List runtime logs**: `genkit log list [options]`
    -   Inspect runtime logs in reverse chronological order (supports `--json`
        and `--fields`).
-   **Piping to parsers**: the **default** trace output is human-oriented (extra
    banner/log lines, possible truncation on large traces), so don't pipe that
    form directly into `jq`. Use `--json` (and `--fields`) for clean JSON, or
    the Dev UI trace viewer (`genkit start`) for complex traces.

## CLI Command Migration (1.x to 2.0)

Genkit CLI 2.0 replaces 1.x colon-delimited commands with space-separated
noun-verb commands and `--json` / `--fields`:

-   `genkit flow:run` -> `genkit flow run` (`flow:batch-run` removed)
-   `genkit trace:list` -> `genkit trace list`
-   `genkit trace:get --format json` -> `genkit trace view --json`
-   `genkit log:list` -> `genkit log list`
-   `genkit docs:list` / `docs:search` / `docs:read` -> `genkit docs list` / `docs search` / `docs view`
-   `genkit start:flutter` -> `genkit start --flutter`

