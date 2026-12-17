# Model Providers

- [Google AI (Gemini)](#google-ai-gemini): Lines 13-50
- [Vertex AI](#vertex-ai): Lines 52-74
- [Anthropic (Claude)](#anthropic-claude): Lines 76-109
- [OpenAI-Compatible (compat_oai)](#openai-compatible-compat_oai): Lines 111-243
- [Decision Models (systemone/exp)](#decision-models-systemoneexp): Lines 245-291
- [Ollama (Local Models)](#ollama-local-models): Lines 293-320
- [Multiple Providers](#multiple-providers): Lines 322-345

---

## Google AI (Gemini)

```go
import "github.com/firebase/genkit/go/plugins/googlegenai"

g := genkit.Init(ctx, genkit.WithPlugins(&googlegenai.GoogleAI{}))
```

**Env var:** `GEMINI_API_KEY` or `GOOGLE_API_KEY` (and optional
`GOOGLE_GENAI_API_VERSION`; defaults to `"v1beta"` when neither `APIVersion` nor
the env var is set).

Model names follow the format `googleai/<model-id>`. Look up the latest model
IDs at https://ai.google.dev/gemini-api/docs/models.

```go
// By name string
ai.WithModelName("googleai/gemini-flash-latest")

// Model ref with provider-specific config
ai.WithModel(googlegenai.ModelRef("googleai/gemini-flash-latest", &genai.GenerateContentConfig{
	ThinkingConfig: &genai.ThinkingConfig{
		ThinkingBudget: genai.Ptr[int32](0), // disable thinking
	},
}))

// Lookup a model instance
m := googlegenai.GoogleAIModel(g, "gemini-flash-latest")
```

Notes (v1.15.0+):

- **Veo video models are Vertex AI only.** Google retired Veo on the Gemini API,
  so `googleai/veo-*` fails with `UNIMPLEMENTED` before sending a request. Use
  `googlegenai.VertexAI` with `vertexai/veo-*` instead.
- **Gemini decision models** (`gemini-decision-*`) are not served by
  `generateContent` and fail on `googleai/`. Register `systemonex.GoogleAI()`
  and use `googleai-decisions/<id>` (see [Decision Models](#decision-models-systemoneexp)).

## Vertex AI

```go
import "github.com/firebase/genkit/go/plugins/googlegenai"

g := genkit.Init(ctx, genkit.WithPlugins(&googlegenai.VertexAI{}))
```

**Env vars:** `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION` (or
`GOOGLE_CLOUD_REGION`). Set the location to `global` for `gemini-3.8-flash`.

Uses Application Default Credentials (`gcloud auth application-default login`).

Model names follow the format `vertexai/<model-id>`. Vertex AI does not serve
the Gemini API's `-latest` aliases, so use a versioned model ID.

```go
ai.WithModelName("vertexai/gemini-3.8-flash")
```

Video generation with Veo uses `genkit.GenerateOperation` on Vertex AI (for
example `vertexai/veo-3.1-generate-001`, `vertexai/veo-3.1-fast-generate-001`,
`vertexai/veo-3.1-lite-generate-001`).

## Anthropic (Claude)

```go
import (
	"github.com/anthropics/anthropic-sdk-go"            // Anthropic SDK types
	ant "github.com/firebase/genkit/go/plugins/anthropic" // Genkit plugin
)

g := genkit.Init(ctx, genkit.WithPlugins(&ant.Anthropic{}))
```

**Env var:** `ANTHROPIC_API_KEY`

Model names follow the format `anthropic/<model-id>`. Look up the latest model
IDs at https://platform.claude.com/docs/en/models/overview. Curated entries
include the current Claude families (such as `claude-sonnet-5-5`,
`claude-opus-5-5`, `claude-haiku-5-5`, `claude-fable-5-2`, and Claude 4.x); any
Claude model ID also resolves dynamically.

```go
// By name
ai.WithModelName("anthropic/claude-sonnet-5-5")

// With provider-specific config (uses Anthropic SDK types via ai.WithConfig)
ai.WithConfig(&anthropic.MessageNewParams{
	Temperature: anthropic.Float(1.0),
	MaxTokens:   *anthropic.IntPtr(2000),
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfEnabled: &anthropic.ThinkingConfigEnabledParam{
			BudgetTokens: *anthropic.IntPtr(1024),
		},
	},
})
```

## OpenAI-Compatible (compat_oai)

Dedicated sub-plugins live under `plugins/compat_oai/`: `openai`, `anthropic`,
`mistral`, `zai`, `deepseek`, `xai`, `kimi`, `dashscope`, and `openrouter`.
Prefer a dedicated sub-plugin over raw `compat_oai.OpenAICompatible` when one
exists — each provides curated capabilities, dynamic resolution, and typed
config.

### OpenAI (`plugins/compat_oai/openai`)

```go
import (
	oai "github.com/firebase/genkit/go/plugins/compat_oai/openai"
	"github.com/openai/openai-go"
)

g := genkit.Init(ctx, genkit.WithPlugins(&oai.OpenAI{})) // OPENAI_API_KEY

resp, err := genkit.Generate(ctx, g,
	ai.WithModel(oai.ModelRef("gpt-5.4", &openai.ChatCompletionNewParams{
		Temperature:         openai.Float(0.2),
		MaxCompletionTokens: openai.Int(1024),
	})),
	ai.WithPrompt("Answer concisely."),
)
```

Catalog and listing notes (v1.15.0+):

- Registers a curated catalog spanning GPT-6 (`gpt-6-astra`, `gpt-6-sol`,
  `gpt-6-luna`, `gpt-6.1-sol`, `gpt-6.1-terra`), GPT-5 (`gpt-5.6-*`, `gpt-5.5`,
  `gpt-5.4`, etc.), `gpt-4.1`, `gpt-4o`, and `o3`, and dynamically resolves any
  other chat model ID while filtering non-chat models out of `ListActions`.
- Models with announced shutdown dates are marked deprecated and log a warning
  on use. Silence the warning per exact model ID via `Models`:
  `&oai.OpenAI{Models: map[string]ai.ModelOptions{"gpt-4o": {Stage:
  ai.ModelStageStable}}}`.
- `gpt-6-astra` and `gpt-6.1-sol` call tools only through the Responses API and
  advertise no tool support here. Other `gpt-5.4` and later chat models support
  Chat Completions tool calling only with `ReasoningEffort` set to `none`
  (`gpt-5.4*` and `gpt-5.5` default to `none`; `gpt-5.6-*`, `gpt-6-sol`,
  `gpt-6-luna`, and `gpt-6.1-terra` default higher and require setting `none`
  when calling tools).
- Embedders (`text-embedding-3-large`, `text-embedding-3-small`,
  `text-embedding-ada-002`) take
  `oai.NewEmbedderRef(id, &oai.TextEmbeddingConfig{...})`.

### Mistral (`plugins/compat_oai/mistral`)

> Requires Genkit Go v1.15.0+.

**Env vars:** `MISTRAL_API_KEY`, optional `MISTRAL_BASE_URL` (defaults to
`https://api.mistral.ai/v1`).

```go
import "github.com/firebase/genkit/go/plugins/compat_oai/mistral"

g := genkit.Init(ctx,
	genkit.WithPlugins(&mistral.Mistral{}),
	genkit.WithDefaultModel("mistral/mistral-small-latest"),
)

resp, err := genkit.Generate(ctx, g,
	ai.WithModel(mistral.ModelRef("mistral-large-4", &mistral.ChatConfig{
		ReasoningEffort: mistral.ReasoningEffortHigh,
		MaxOutputTokens: 1024,
	})),
	ai.WithPrompt("Explain mixture-of-experts models."),
)
```

Curated chat models include `mistral-large-4` (alias `mistral-large-latest`),
`mistral-small-latest`, `ministral-14b-latest`, `ministral-8b-latest`,
`ministral-3b-latest`, and `codestral-latest`; any Mistral chat model also
resolves on demand. `mistral.ChatConfig` supports `ReasoningEffort` (`none`,
`low`, `medium`, `high`, `max` depending on model), `SafePrompt`,
`PromptCacheKey`, and `ServiceTier` (`auto`, `standard_only`). Reasoning comes
back via `resp.Reasoning()`.

Mistral embedders (`mistral-embed`, `codestral-embed`) use
`mistral.EmbedderRef` and `mistral.EmbedConfig` (`Dimensions` maps to Mistral's
`output_dimension`):

```go
res, err := genkit.Embed(ctx, g,
	ai.WithEmbedder(mistral.EmbedderRef("codestral-embed", &mistral.EmbedConfig{
		Dimensions: 256,
	})),
	ai.WithTextDocs("func main() {}"),
)
```

### Z.ai (`plugins/compat_oai/zai`)

**Env vars:** `ZAI_API_KEY`, optional `ZAI_BASE_URL`.

```go
import "github.com/firebase/genkit/go/plugins/compat_oai/zai"

g := genkit.Init(ctx, genkit.WithPlugins(&zai.ZAI{}))

resp, err := genkit.Generate(ctx, g,
	ai.WithModel(zai.ModelRef("glm-5.4", &zai.ChatConfig{
		ReasoningEffort: zai.ReasoningEffortMedium,
	})),
	ai.WithPrompt("Answer concisely."),
)
```

As of v1.15.0, the curated catalog includes multimodal `zai/glm-5.4` alongside
the `glm-5.3`, `glm-5.2`, `glm-5.1`, and `glm-5.3-flash*` lines, and
`zai.ChatConfig` adds `ReasoningEffort` (`zai.ReasoningEffortNone` through
`zai.ReasoningEffortMax`, defaulting to `max`; `glm-5.3` and `glm-5.3-flash*`
accept only `low`, `high`, and `max`). `Thinking.ClearThinking` defaults to
`false` on GLM 5.4+ and `true` on earlier models.

### Custom OpenAI-compatible endpoints

For any other OpenAI-compatible endpoint, use `compat_oai.OpenAICompatible`:

```go
import "github.com/firebase/genkit/go/plugins/compat_oai"

customPlugin := &compat_oai.OpenAICompatible{
	Provider: "my-provider", // unique identifier
	APIKey:   os.Getenv("MY_API_KEY"),
	BaseURL:  "https://custom-endpoint/v1",
}
g := genkit.Init(ctx, genkit.WithPlugins(customPlugin))

model := customPlugin.DefineModel("my-provider", "my-model", ai.ModelOptions{})
// Use with: ai.WithModel(model)
```

## Decision Models (systemone/exp)

> Preview API (`github.com/firebase/genkit/go/plugins/systemone/exp`, imported
> as `systemonex`). `systemonex.GoogleAI()` requires Genkit Go v1.15.0+.

System One decision models evaluate a state against typed questions (`Choice`,
`Score`, `Noul`, `NoulOf`) and return calibrated probabilities via
`genkit.GenerateData`.

```go
import systemonex "github.com/firebase/genkit/go/plugins/systemone/exp"

type Dept string

func (Dept) Criteria() map[Dept]string {
	return map[Dept]string{
		"billing":   "Payments, invoicing, refunds",
		"technical": "Bugs, outages, integrations",
		"other":     "None of the above",
	}
}

type Triage struct {
	Department systemonex.Choice[Dept] `json:"department" jsonschema_description:"Which team should handle this?"`
	IsUrgent   systemonex.Noul         `json:"is_urgent"  jsonschema_description:"Does the ticket express time pressure?"`
}

// Gemini Decisions API (v1.15.0+, uses GEMINI_API_KEY or GOOGLE_API_KEY)
g := genkit.Init(ctx, genkit.WithPlugins(systemonex.GoogleAI()))

out, _, err := genkit.GenerateData[Triage](ctx, g,
	ai.WithModelName("googleai-decisions/gemini-decision-1"),
	ai.WithPrompt(ticket),
)
```

`systemonex.GoogleAI()` registers under provider `googleai-decisions` (so it can
coexist with `googlegenai.GoogleAI`) and supports images, audio, video, and
PDFs. Other built-in server constructors:

| Constructor | Example Model | Key Env Var |
| --- | --- | --- |
| `systemonex.GoogleAI()` | `googleai-decisions/gemini-decision-1` | `GEMINI_API_KEY` or `GOOGLE_API_KEY` |
| `systemonex.TypeSafe()` | `typesafe/jev-1.13.0` | `TYPESAFE_API_KEY` |
| `systemonex.OpenRouter()` | `openrouter-decisions/liquid/d1` | `OPENROUTER_API_KEY` |
| `systemonex.Ollama()` | `ollama-decisions/clef` | none (`http://localhost:11434`) |
| `systemonex.WorkersAI(accountID)` | `cloudflare-decisions/@cf/cloudflare/clef` | `CLOUDFLARE_API_TOKEN` |

## Ollama (Local Models)

```go
import "github.com/firebase/genkit/go/plugins/ollama"

ollamaPlugin := &ollama.Ollama{
	ServerAddress: "http://localhost:11434",
	Timeout:       60, // seconds
}
g := genkit.Init(ctx, genkit.WithPlugins(ollamaPlugin))
```

Define models explicitly:

```go
model := ollamaPlugin.DefineModel(g,
	ollama.ModelDefinition{
		Name: "llama3.1",
		Type: "chat", // or "generate"
	},
	nil, // optional *ModelOptions
)
```

Use with:
```go
ai.WithModel(model)
```

## Multiple Providers

Register multiple plugins in a single Genkit instance:

```go
g := genkit.Init(ctx,
	genkit.WithPlugins(
		&googlegenai.GoogleAI{},
		&ant.Anthropic{},
	),
	genkit.WithDefaultModel("googleai/gemini-flash-latest"),
)

// Use different models per call
text1, _ := genkit.GenerateText(ctx, g,
	ai.WithModelName("googleai/gemini-flash-latest"),
	ai.WithPrompt("Hello from Gemini"),
)

text2, _ := genkit.GenerateText(ctx, g,
	ai.WithModelName("anthropic/claude-sonnet-5-5"),
	ai.WithPrompt("Hello from Claude"),
)
```
