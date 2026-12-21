# Model Providers

- [Google AI (Gemini)](#google-ai-gemini): Lines 13-39
- [Vertex AI](#vertex-ai): Lines 41-65
- [Anthropic (Claude)](#anthropic-claude): Lines 67-99
- [OpenAI-Compatible (compat_oai)](#openai-compatible-compat_oai): Lines 101-224
- [Decision Models (plugins/systemone/exp, Experimental)](#decision-models-pluginssystemoneexp-experimental): Lines 226-252
- [Ollama (Local Models)](#ollama-local-models): Lines 254-281
- [Multiple Providers](#multiple-providers): Lines 283-306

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

**Video generation (Veo) is Vertex AI only:** as of v1.15.0, `googleai/veo-*`
fails with `UNIMPLEMENTED` because Google retired Veo on the Gemini API. Use
Vertex AI models (`vertexai/veo-3.1-generate-001`,
`vertexai/veo-3.1-fast-generate-001`, `vertexai/veo-3.1-lite-generate-001`)
with `genkit.GenerateOperation` and `&genai.GenerateVideosConfig{...}`.

## Anthropic (Claude)

```go
import (
	sdk "github.com/anthropics/anthropic-sdk-go"           // Anthropic SDK types
	"github.com/firebase/genkit/go/plugins/anthropic"      // Genkit plugin
)

g := genkit.Init(ctx, genkit.WithPlugins(&anthropic.Anthropic{}))
```

**Env var:** `ANTHROPIC_API_KEY`

Model names follow the format `anthropic/<model-id>`. Curated families include
`claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`,
and earlier 4.5+ releases; any Claude model ID resolves on demand. Look up the
latest model IDs at https://platform.claude.com/docs/en/models/overview.

```go
// By name
ai.WithModelName("anthropic/claude-sonnet-5-5")

// Model ref with provider-specific config (uses Anthropic SDK types)
// Sonnet 5.5 uses adaptive thinking (a fixed OfEnabled budget is rejected);
// tune depth with OutputConfig.Effort.
ai.WithModel(anthropic.ModelRef("claude-sonnet-5-5", &sdk.MessageNewParams{
	MaxTokens: 4000,
	Thinking: sdk.ThinkingConfigParamUnion{
		OfAdaptive: &sdk.ThinkingConfigAdaptiveParam{},
	},
	OutputConfig: sdk.OutputConfigParam{Effort: sdk.OutputConfigEffortLow},
}))
```

## OpenAI-Compatible (`compat_oai`)

Dedicated provider plugins live under `plugins/compat_oai/*` (including
`openai`, `mistral`, `zai`, `anthropic`, `deepseek`, `xai`, `kimi`,
`dashscope`, and `openrouter`). They resolve models dynamically by name, list
models from the provider API, and accept typed per-request configs.

### OpenAI (`plugins/compat_oai/openai`)

```go
import (
	oai "github.com/firebase/genkit/go/plugins/compat_oai/openai"
	"github.com/openai/openai-go"
)

g := genkit.Init(ctx,
	genkit.WithPlugins(&oai.OpenAI{}),
	genkit.WithDefaultModel("openai/gpt-5.4"),
)

resp, err := genkit.Generate(ctx, g,
	ai.WithModel(oai.ModelRef("gpt-5.4", &openai.ChatCompletionNewParams{
		MaxCompletionTokens: openai.Int(1024),
	})),
	ai.WithPrompt("Write a haiku about Go."),
)
```

**Env var:** `OPENAI_API_KEY` (optional `OPENAI_ORG_ID`, `OPENAI_PROJECT_ID`)

- **Model catalog (v1.15.0+):** curates the GPT-6 line (`gpt-6-astra`,
  `gpt-6-sol`, `gpt-6-luna`, `gpt-6.1-sol`, `gpt-6.1-terra`), GPT-5 line
  (`gpt-5.6-*`, `gpt-5.5`, `gpt-5.4`, `gpt-5-search-api`), `gpt-4.1`,
  `gpt-4o`, and `o3`. Any served chat model ID resolves on demand; dynamic
  listing omits non-chat and Responses-only models.
- **Deprecations:** catalog models with announced shutdown dates (`gpt-5`,
  `gpt-5-mini`, `gpt-5-nano`, `o3`, `gpt-4.1*`, `gpt-4o*`, `gpt-5.1`,
  `gpt-5.4-nano`) log a warning when used. Silence a warning for a specific ID
  with
  `&oai.OpenAI{Models: map[string]ai.ModelOptions{"<id>": {Stage:
  ai.ModelStageStable}}}`.
- **Tool-calling constraints:** `gpt-6-astra`, `gpt-6.1-sol`, and
  `gpt-5-search-api` do not support tools in Chat Completions. `gpt-5.6-*`,
  `gpt-6-sol`, `gpt-6-luna`, and `gpt-6.1-terra` default to non-`none`
  reasoning effort and require `ReasoningEffort` set to `none` when calling
  tools in Chat Completions.

### Mistral (`plugins/compat_oai/mistral`)

> Requires Genkit Go v1.15.0+.

```go
import "github.com/firebase/genkit/go/plugins/compat_oai/mistral"

g := genkit.Init(ctx,
	genkit.WithPlugins(&mistral.Mistral{}),
	genkit.WithDefaultModel("mistral/mistral-small-latest"),
)

// Typed chat config (ReasoningEffort, MaxOutputTokens, SafePrompt, ServiceTier, etc.)
resp, err := genkit.Generate(ctx, g,
	ai.WithModel(mistral.ModelRef("mistral-large-4", &mistral.ChatConfig{
		ReasoningEffort: mistral.ReasoningEffortHigh,
		MaxOutputTokens: 1024,
	})),
	ai.WithPrompt("Explain mixture-of-experts models."),
)

// Embedders: mistral/mistral-embed and mistral/codestral-embed
res, err := genkit.Embed(ctx, g,
	ai.WithEmbedder(mistral.EmbedderRef("codestral-embed", &mistral.EmbedConfig{
		Dimensions: 256,
	})),
	ai.WithTextDocs("func main() {}"),
)
```

**Env var:** `MISTRAL_API_KEY` (optional `MISTRAL_BASE_URL`, defaults to
`https://api.mistral.ai/v1`). Curated chat models include `mistral-large-4`
(`mistral-large-latest`), `mistral-small-latest`, `ministral-14b-latest`,
`ministral-8b-latest`, `ministral-3b-latest`, and `codestral-latest`; any
served Mistral chat model resolves on demand.

### Z.ai / GLM (`plugins/compat_oai/zai`)

```go
import "github.com/firebase/genkit/go/plugins/compat_oai/zai"

g := genkit.Init(ctx, genkit.WithPlugins(&zai.ZAI{}))

resp, err := genkit.Generate(ctx, g,
	ai.WithModel(zai.ModelRef("glm-5.4", &zai.ChatConfig{
		ReasoningEffort: zai.ReasoningEffortLow, // v1.15.0+; GLM 5.2+ (none..max)
	})),
	ai.WithPrompt("Answer concisely."),
)
```

**Env var:** `ZAI_API_KEY` (optional `ZAI_BASE_URL`). Curated models include
multimodal `glm-5.4`, text models (`glm-5.3`, `glm-5.2`, `glm-5.1`,
`glm-5-turbo`, `glm-5`), and vision models (`glm-5.3-flash*`, `glm-5v-turbo`).

### Custom OpenAI-Compatible Endpoint

For an endpoint without a dedicated sub-plugin, use
`compat_oai.OpenAICompatible` directly:

```go
import "github.com/firebase/genkit/go/plugins/compat_oai"

customPlugin := &compat_oai.OpenAICompatible{
	Provider: "custom",
	APIKey:   os.Getenv("CUSTOM_API_KEY"),
	BaseURL:  "https://custom-endpoint/v1",
}
g := genkit.Init(ctx, genkit.WithPlugins(customPlugin))

model := customPlugin.DefineModel("custom", "my-model", ai.ModelOptions{})
```

Use with:
```go
ai.WithModel(model)
```

## Decision Models (`plugins/systemone/exp`, Experimental)

`github.com/firebase/genkit/go/plugins/systemone/exp` (imported as
`systemonex`) integrates System One decision models that evaluate a state
against typed questions (`Choice`, `Score`, `Noul`, `NoulOf`) and return
calibrated probabilities via `genkit.GenerateData`.

As of v1.15.0, `systemonex.GoogleAI()` adds Google's Gemini Decisions API
(`googleai-decisions/gemini-decision-1`, using `GEMINI_API_KEY` or
`GOOGLE_API_KEY`). Sibling constructors: `systemonex.TypeSafe()`,
`systemonex.OpenRouter()`, `systemonex.Ollama()`, and
`systemonex.WorkersAI(accountID)`.

```go
import systemonex "github.com/firebase/genkit/go/plugins/systemone/exp"

g := genkit.Init(ctx, genkit.WithPlugins(systemonex.GoogleAI()))

out, resp, err := genkit.GenerateData[Triage](ctx, g,
	ai.WithModelName("googleai-decisions/gemini-decision-1"),
	ai.WithConfig(&systemonex.Config{MediaResolution: "low"}), // low | medium | high | ultra_high (Gemini API only)
	ai.WithPrompt(ticket),
)
```

`GoogleAI()` accepts images, audio, video, and PDFs (inline or by HTTPS URL),
and populates `Noul.Confidence` alongside `Probability`.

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
