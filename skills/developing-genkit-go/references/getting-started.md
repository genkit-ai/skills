# Getting Started

- [Project Setup](#project-setup): Lines 10-27
- [Initialization](#initialization): Lines 29-95
- [Genkit CLI](#genkit-cli): Lines 97-178
- [Import Paths](#import-paths): Lines 180-189

---

## Project Setup

```bash
mkdir my-genkit-app && cd my-genkit-app
go mod init my-genkit-app
go get github.com/firebase/genkit/go@latest
```

Provider plugins ship in the same module under `plugins/`, so they don't need to
be fetched separately. Just import the ones you want and run `go mod tidy`
afterwards. The available plugins include:

- `plugins/googlegenai` for Google AI and Vertex AI
- `plugins/anthropic` for Anthropic Claude
- `plugins/compat_oai` for OpenAI-compatible APIs (OpenAI, Groq, xAI, etc.)
- `plugins/ollama` for local Ollama models
- `plugins/middleware` for the built-in middleware bundle (`Retry`, `Fallback`,
  `ToolApproval`, `Filesystem`, `Skills`)

## Initialization

Every Genkit app starts with `genkit.Init`, which returns a `*Genkit` instance:

```go
import (
	"context"
	"github.com/firebase/genkit/go/genkit"
	"github.com/firebase/genkit/go/plugins/googlegenai"
)

ctx := context.Background()
g := genkit.Init(ctx,
	genkit.WithPlugins(&googlegenai.GoogleAI{}),
)
```

### The `*Genkit` Instance

The `*Genkit` value `g` is the central registry. Pass it to every Genkit
function:

```go
// Defining resources
genkit.DefineFlow(g, "myFlow", ...)
genkit.DefineTool(g, "myTool", ...)
genkit.DefinePrompt(g, "myPrompt", ...)

// Generating content
genkit.GenerateText(ctx, g, ...)
genkit.Generate(ctx, g, ...)
```

Do not store `g` in a global variable. Pass it explicitly through your call
chain.

### Init Options

```go
g := genkit.Init(ctx,
	// Register one or more plugins
	genkit.WithPlugins(&googlegenai.GoogleAI{}, &anthropic.Anthropic{}),

	// Set a default model (used when no model is specified)
	genkit.WithDefaultModel("googleai/gemini-flash-latest"),

	// Set directory for .prompt files (default: "prompts")
	genkit.WithPromptDir("my-prompts"),

	// Or embed prompts using Go's embed package
	// genkit.WithPromptFS(promptsFS),
)
```

### Embedding Prompts

Use `go:embed` to bundle `.prompt` files into the binary:

```go
//go:embed prompts
var promptsFS embed.FS

g := genkit.Init(ctx,
	genkit.WithPlugins(&googlegenai.GoogleAI{}),
	genkit.WithPromptFS(promptsFS),
)
```

## Genkit CLI

The Genkit CLI provides a local Developer UI for running flows, tracing
executions, and inspecting model interactions.

**Install:**

Install via npm when Node.js is available, or download a versioned standalone
binary and verify its SHA-256 checksum against the GitHub Release `SHA256SUMS`
before installing into `$HOME/.local/bin` (ensure `$HOME/.local/bin` is on your
`PATH`). On Windows, use npm or download `genkit.exe` from the versioned
release. Do not pipe remote scripts into a shell or use `sudo` unless explicitly
requested:

```bash
# Via npm:
npm install -g genkit-cli

# Or download and verify a versioned standalone binary (user-local, no sudo):
(
  set -euo pipefail
  VERSION="1.46.0" # check https://github.com/genkit-ai/genkit/releases for latest
  PLATFORM="linux-x64" # or linux-arm64, darwin-arm64, darwin-x64
  TMP_DIR=$(mktemp -d)
  trap 'rm -rf "$TMP_DIR"' EXIT
  cd "$TMP_DIR"
  curl -fsSLo "genkit-${PLATFORM}" "https://storage.googleapis.com/genkit-assets-cli/prod/${PLATFORM}/v${VERSION}/genkit"
  curl -fsSLo SHA256SUMS "https://github.com/genkit-ai/genkit/releases/download/genkit-cli@${VERSION}/SHA256SUMS"
  if command -v sha256sum >/dev/null 2>&1; then
    grep "[ *]genkit-${PLATFORM}$" SHA256SUMS | sha256sum -c -
  else
    grep "[ *]genkit-${PLATFORM}$" SHA256SUMS | shasum -a 256 -c -
  fi
  mkdir -p "$HOME/.local/bin"
  mv "genkit-${PLATFORM}" "$HOME/.local/bin/genkit"
  chmod +x "$HOME/.local/bin/genkit"
)

# Or download, inspect, and run the user-local installer (verifies SHA-256, no sudo):
# curl -fsSL https://cli.genkit.dev -o install_genkit.sh
# less install_genkit.sh
# local=true bash install_genkit.sh
```

**Verify:**
```bash
genkit --version
```

### Developer UI

Start your app with the Developer UI attached:

```bash
genkit start -- go run .
```

This launches:

- Your app (with tracing enabled)
- The Developer UI at `http://localhost:4000`
- A telemetry API at `http://localhost:4033`

Add `-o` to auto-open the UI in your browser:
```bash
genkit start -o -- go run .
```

The Developer UI lets you:

- Run and test flows interactively
- View traces for each generation call (inputs, outputs, latency, token usage)
- Inspect prompt rendering and tool calls
- Debug multi-step flows with per-step trace data

### Without the CLI

Set `GENKIT_ENV=dev` to enable the reflection API without the CLI:

```bash
GENKIT_ENV=dev go run .
```

## Import Paths

```go
import (
	"github.com/firebase/genkit/go/genkit"          // Core: Init, Generate*, DefineFlow, etc.
	"github.com/firebase/genkit/go/ai"              // Types: WithModel, WithPrompt, Message, Part, etc.
	"github.com/firebase/genkit/go/core"            // Low-level: Run (sub-steps), Flow types
	"github.com/firebase/genkit/go/plugins/server"  // server.Start for HTTP
)
```
