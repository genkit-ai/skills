# Model Providers

- [Google AI (Gemini)](#google-ai-gemini): Lines 13-39
- [Vertex AI](#vertex-ai): Lines 41-65
- [Anthropic (Claude)](#anthropic-claude): Lines 67-100
- [OpenAI-Compatible (compat_oai)](#openai-compatible-compat_oai): Lines 102-218
- [Decision Models (System One, Experimental)](#decision-models-system-one-experimental): Lines 220-247
- [Ollama (Local Models)](#ollama-local-models): Lines 249-276
- [Multiple Providers](#multiple-providers): Lines 278-301

---

## Google AI (Gemini)

```go
import "github.com/firebase/genkit/go/plugins/googlegenai"

g := genkit.Init(ctx, genkit.WithPlugins(&googlegenai.GoogleAI{}))
```

**Env var:** `GEMINI_API_KEY` or `GOOGLE_API_KEY`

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

**Veo video generation (Vertex AI only as of v1.15.0):** Google retired Veo on
the Gemini API, so `googleai/veo-*` fails with `UNIMPLEMENTED` before sending a
request. Use Vertex AI with `genkit.GenerateOperation` and a Veo 3.1 model
(`vertexai/veo-3.1-generate-001`, `vertexai/veo-3.1-fast-generate-001`, or
`vertexai/veo-3.1-lite-generate-001`).

## Anthropic (Claude)

```go
import (
	sdk "github.com/anthropics/anthropic-sdk-go"           // Anthropic SDK types
	"github.com/firebase/genkit/go/plugins/anthropic"      // Genkit plugin
)

g := genkit.Init(ctx, genkit.WithPlugins(&anthropic.Anthropic{}))
```

**Env var:** `ANTHROPIC_API_KEY` (`ANTHROPIC_BASE_URL` overrides the endpoint)

Model names follow the format `anthropic/<model-id>`. Curated families include
`claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, and
`claude-haiku-5-5` (plus earlier 4.x models; `claude-sonnet-4-5` was retired in
v1.15.0). Any Claude model ID resolves on demand. Look up the latest model IDs
at https://platform.claude.com/docs/en/models/overview.

```go
// By name
ai.WithModelName("anthropic/claude-sonnet-5-5")

// Model ref with provider-specific config (uses Anthropic SDK types).
// Sonnet 5.5 thinks adaptively (OfAdaptive + Effort); fixed Thinking.OfEnabled
// budgets and Temperature are rejected on Claude 4.7+/5.x models.
ai.WithModel(anthropic.ModelRef("claude-sonnet-5-5", &sdk.MessageNewParams{
	MaxTokens: 4000,
	Thinking: sdk.ThinkingConfigParamUnion{
		OfAdaptive: &sdk.ThinkingConfigAdaptiveParam{},
	},
	OutputConfig: sdk.OutputConfigParam{Effort: sdk.OutputConfigEffortLow},
}))
```

## OpenAI-Compatible (`compat_oai`)

Genkit ships dedicated provider subpackages under `plugins/compat_oai/` (such as
`openai`, `mistral`, `zai`, `anthropic`, `deepseek`, `xai`, `kimi`, `dashscope`,
and `openrouter`) plus the generic `compat_oai.OpenAICompatible` plugin for
custom endpoints.

### OpenAI (`compat_oai/openai`)

```go
import (
	"github.com/openai/openai-go"
	oai "github.com/firebase/genkit/go/plugins/compat_oai/openai"
)

g := genkit.Init(ctx,
	genkit.WithPlugins(&oai.OpenAI{}), // reads OPENAI_API_KEY
	genkit.WithDefaultModel("openai/gpt-5.4"),
)

resp, err := genkit.Generate(ctx, g,
	ai.WithModel(oai.ModelRef("gpt-5.4", &openai.ChatCompletionNewParams{
		Temperature:         openai.Float(0.2),
		MaxCompletionTokens: openai.Int(1024),
	})),
	ai.WithPrompt("Answer concisely."),
)
```

Key v1.15.0 catalog & config notes:

- The curated catalog spans the GPT-6 line (`gpt-6-astra`, `gpt-6-sol`,
  `gpt-6-luna`, `gpt-6.1-sol`, `gpt-6.1-terra`), GPT-5 (`gpt-5.6-*`, `gpt-5.5`,
  `gpt-5.4`, etc.), `gpt-4.1`, `gpt-4o`, and `o3`. Models with announced
  shutdown dates (`gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `o3`, `gpt-4.1*`,
  `gpt-4o*`, `gpt-5.1`, `gpt-5.4-nano`) are marked deprecated and log a warning.
- GPT-5+ models reject the legacy `max_tokens` field; use `MaxCompletionTokens`.
- In Chat Completions, `gpt-6-astra` and `gpt-6.1-sol` do not advertise tool
  support (Responses API only), and `gpt-5.4`+ chat models only call tools with
  `ReasoningEffort` set to `none` (`gpt-5.4*` and `gpt-5.5` default to `none`;
  `gpt-5.6-*`, `gpt-6-sol`, `gpt-6-luna`, and `gpt-6.1-terra` default higher and
  require setting `ReasoningEffort` to `none` when passing tools).
- Embedders (`text-embedding-3-large`, `text-embedding-3-small`,
  `text-embedding-ada-002`) use
  `oai.NewEmbedderRef(id, &oai.TextEmbeddingConfig{Dimensions: ...})`.

### Mistral (`compat_oai/mistral`, v1.15.0+)

```go
import "github.com/firebase/genkit/go/plugins/compat_oai/mistral"

g := genkit.Init(ctx,
	genkit.WithPlugins(&mistral.Mistral{}), // reads MISTRAL_API_KEY (and optional MISTRAL_BASE_URL)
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

Curated chat models include `mistral-large-4` (`mistral-large-latest`),
`mistral-small-latest`, `ministral-14b-latest`, `ministral-8b-latest`,
`ministral-3b-latest`, `codestral-latest`, and `mistral-medium-latest`
(deprecated); any chat model Mistral serves resolves on demand. Embedders
(`mistral-embed`, `codestral-embed`) use
`mistral.EmbedderRef(id, &mistral.EmbedConfig{Dimensions: ...})`.

### Z.ai (`compat_oai/zai`)

```go
import "github.com/firebase/genkit/go/plugins/compat_oai/zai"

g := genkit.Init(ctx,
	genkit.WithPlugins(&zai.ZAI{}), // reads ZAI_API_KEY (and optional ZAI_BASE_URL)
	genkit.WithDefaultModel("zai/glm-5.4"),
)

resp, err := genkit.Generate(ctx, g,
	ai.WithModel(zai.ModelRef("glm-5.4", &zai.ChatConfig{
		ReasoningEffort: zai.ReasoningEffortMedium,
	})),
	ai.WithPrompt("Answer concisely."),
)
```

As of v1.15.0, the curated catalog includes multimodal `glm-5.4`, text models
such as `glm-5.3` and `glm-5.2`, and the `glm-5.3-flash` vision family, and
`zai.ChatConfig` supports `ReasoningEffort` (`zai.ReasoningEffortNone` through
`zai.ReasoningEffortMax`, for GLM 5.2+).

### Custom OpenAI-Compatible Endpoints

For any other OpenAI-compatible server, configure `compat_oai.OpenAICompatible`
and define models explicitly:

```go
import "github.com/firebase/genkit/go/plugins/compat_oai"

customPlugin := &compat_oai.OpenAICompatible{
	Provider: "myprovider",
	APIKey:   os.Getenv("MY_PROVIDER_API_KEY"),
	BaseURL:  "https://custom-endpoint/v1",
}
g := genkit.Init(ctx, genkit.WithPlugins(customPlugin))

model := customPlugin.DefineModel("myprovider", "my-model", ai.ModelOptions{})
```

Use with:
```go
ai.WithModel(model)
```

## Decision Models (System One, Experimental)

`github.com/firebase/genkit/go/plugins/systemone/exp` (imported as `systemonex`)
adds System One decision models (classification, scoring, routing, guardrails)
via `genkit.GenerateData` with `Choice`, `Score`, `Noul`, and `NoulOf` fields.

Built-in server presets:

- `systemonex.GoogleAI()` (v1.15.0+): Gemini Decisions API
  (`googleai-decisions/gemini-decision-1`), reads `GEMINI_API_KEY` or
  `GOOGLE_API_KEY`; supports images, audio, video, and PDFs (inline or by HTTPS
  URL) plus `Config.MediaResolution` (`low`, `medium`, `high`, `ultra_high`).
- `systemonex.TypeSafe()` (`typesafe/jev-1.13.0`, `TYPESAFE_API_KEY`),
  `systemonex.OpenRouter()` (`openrouter-decisions/...`, `OPENROUTER_API_KEY`),
  `systemonex.Ollama()` (`ollama-decisions/clef`), and
  `systemonex.WorkersAI(accountID)` (`cloudflare-decisions/...`,
  `CLOUDFLARE_API_TOKEN`).

```go
import systemonex "github.com/firebase/genkit/go/plugins/systemone/exp"

g := genkit.Init(ctx, genkit.WithPlugins(systemonex.GoogleAI()))

out, _, err := genkit.GenerateData[Triage](ctx, g,
	ai.WithModelName("googleai-decisions/gemini-decision-1"),
	ai.WithPrompt(ticket),
)
```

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
		&anthropic.Anthropic{},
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
