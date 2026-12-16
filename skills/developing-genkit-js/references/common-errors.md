# Common Errors & Pitfalls

- [When Typecheck Fails](#when-typecheck-fails): Lines 14-17
- [Genkit v1.x vs Pre-1.0 Migration](#genkit-v1x-vs-pre-10-migration): Lines 19-128
- [Zod and Schema Errors](#zod-and-schema-errors): Lines 130-139
- [Tool Usage](#tool-usage): Lines 141-152
- [Handling Failures in Tool Loops](#handling-failures-in-tool-loops): Lines 154-198
- [Plugin Migrations (Google GenAI and OpenAI)](#plugin-migrations-google-genai-and-openai): Lines 200-232
- [Multimodal and Image Generation](#multimodal-and-image-generation): Lines 234-244
- [Audio and Speech Generation](#audio-and-speech-generation): Lines 246-253

---

## When Typecheck Fails

**Before searching source code or docs**, check the sections below. Many type
errors are caused by deprecated APIs or incorrect imports.

## Genkit v1.x vs Pre-1.0 Migration

Genkit v1.x introduced significant API changes. This section covers critical
syntax updates.

### Package Imports

- **Correct**: Import core functionality (zod, genkit) from the main `genkit`
  package and plugins from their specific packages.
  ```ts
  import { z, genkit } from 'genkit';
  import { googleGenAI } from '@genkit-ai/google-genai';
  ```

- **Incorrect (Pre-1.0)**: Importing from `@genkit-ai/ai`, `@genkit-ai/core`, or
  `@genkit-ai/flow`. These packages are internal/deprecated for direct use.
  ```ts
  import { genkit } from "@genkit-ai/core"; // INCORRECT
  import { defineFlow } from "@genkit-ai/flow"; // INCORRECT
  ```

### Model References

- **Correct**: Use plugin-specific model factories or string identifiers
  (prefaced by plugin name).
  ```ts
  // Using unified Google GenAI plugin (v2.x - Preferred)
  await ai.generate({ model: googleGenAI.model('gemini-flash-latest'), ... });

  // Using string identifier
  await ai.generate({ model: 'googlegenai/gemini-flash-latest', ... });
  // Enterprise / Vertex AI (when configured with googleGenAI({ enterprise: true }))
  await ai.generate({ model: 'googlegenai/gemini-3.8-flash', ... });
  ```
- **Incorrect**: Using imported model objects directly or string identifiers
  without plugin name.
  ```ts
  await ai.generate({ model: gemini15Pro, ... }); // INCORRECT (Pre-1.0)
  await ai.generate({ model: 'gemini-flash-latest', ... }); // INCORRECT (No plugin prefix)
  ```

### Model Selection (Google AI)

- **Preferred**: Use latest model aliases (e.g. `gemini-flash-latest`) for best
  performance and features on the Gemini Developer API.
  ```ts
  model: googleGenAI.model('gemini-flash-latest') // PREFERRED
  ```
- **DEPRECATED**: Versioned legacy models (like `gemini-1.5-flash` or
  `gemini-2.5-flash`) should be updated to latest aliases.
  ```ts
  model: googleGenAI.model('gemini-1.5-flash') // DEPRECATED (Use gemini-flash-latest instead)
  ```
- **Gemini Enterprise Agent Platform (Vertex AI)**: Does not serve `-latest`
  aliases. Use a versioned ID such as `googleGenAI.model('gemini-3.8-flash')`
  (or `vertexai/gemini-3.8-flash` on the legacy `vertexAI()` alias).

### Response Access

- **Correct (v1.x)**: Access properties directly.
  ```ts
  response.text; // CORRECT
  response.output; // CORRECT
  ```
- **Incorrect (Pre-1.0)**: Calling as methods.
  ```ts
  response.text(); // INCORRECT
  response.output(); // INCORRECT
  ```

### Streaming Generation

- **Correct (v1.x)**: Do NOT await `generateStream`. Iterate over `stream`
  directly. Await `response` property for final result.
  ```ts
  const {stream, response} = ai.generateStream(...); // NO await here
  for await (const chunk of stream) { ... }          // Iterate stream
  const finalResponse = await response;              // Await response property
  ```
- **Incorrect (Pre-1.0)**: Calling stream as a function or awaiting the
  generator incorrectly.
  ```ts
  for await (const chunk of stream()) { ... } // INCORRECT
  await response();                           // INCORRECT
  ```

### Initialization

- **Correct (v1.x)**: Instantiate `genkit`.
  ```ts
  const ai = genkit({ plugins: [...] });
  ```
- **Incorrect (Pre-1.0)**: Global configuration.
  ```ts
  configureGenkit({ plugins: [...] }); // INCORRECT
  ```

### Flow Definitions

- **Correct (v1.x)**: Define flows on the `ai` instance.
  ```ts
  ai.defineFlow({...}, (input) => {...});
  ```
- **Incorrect (Pre-1.0)**: Importing `defineFlow` globally.
  ```ts
  import { defineFlow } from "@genkit-ai/flow"; // INCORRECT
  ```

You should never import `@genkit-ai/flow`, `@genkit-ai/ai` or `@genkit-ai/core`
packages directly.

## Zod and Schema Errors

- **Import Source**: ALWAYS use `import { z } from "genkit"`.
  - Using `zod` directly from `zod` package may cause instance mismatches or
    compatibility issues.
- **Supported Types**: Stick to basic types: scalar (`string`, `number`,
  `boolean`), `object`, and `array`.
  - Avoid complex Zod features unless strictly necessary and verified.
- **Descriptions**: Always use `.describe('...')` for fields in output schemas
  to guide the LLM.

## Tool Usage

- **Tool Not Found**: Ensure tools are registered in the `tools` array of
  `generate` or provided via plugins.
- **MCP Tools**: Use the `ServerName:tool_name` format when referencing MCP
  tools.
- **Idempotent Tool Restarts (`toolRequest.ref`)**: `ToolRunOptions` (second
  argument to a tool handler) includes `toolRequest?: ToolRequest` when invoked
  by `generate`. `toolRequest.ref` is the model's tool call ID and stays the
  same across interrupt restarts, so combine it with a conversation or session
  ID to deduplicate side effects (it is absent when the provider omits an ID or
  when the tool is called directly).

## Handling Failures in Tool Loops

- **Generation errors return on the response by default (v2.x).** Once the
  request resolves, a failed `ai.generate()` call resolves with `res.error`,
  `res.finishReason` (`'failed'`, `'aborted'`, or `'blocked'`), and
  `res.output === null` instead of throwing (`throwOnError` was removed). For
  `'failed'` or `'aborted'`, `res.messages` holds the conversation up to the
  last completed tool round so you can retry without re-running tools that
  already succeeded:
  ```ts
  const opts = { model: googleGenAI.model('gemini-flash-latest'), tools: [getWeather] };
  let res = await ai.generate({ ...opts, prompt: 'What should I wear in Tokyo?' });
  if (res.finishReason === 'failed' || res.finishReason === 'aborted') {
    console.warn(res.error?.status, res.error?.message); // e.g. INTERNAL, tool "getWeather" failed
    res = await ai.generate({ ...opts, messages: res.messages }); // safe to resend
  }
  ```
  To throw on failure instead, call `throwIfError()`:
  ```ts
  const { text } = (
    await ai.generate({ model: googleGenAI.model('gemini-flash-latest'), prompt: 'Hello' })
  ).throwIfError();
  ```
  `aborted` means the caller stopped it (abort signal, timeout, `maxTurns`);
  `failed` means something broke. Errors before the request resolves (unknown
  model/tool, invalid options) still throw. (On Genkit 1.x, `generate()` throws
  by default unless `throwOnError: false` is set.)
- **Tool errors soft-fail by default (v2.x).** Errors thrown by tools during
  generation are caught and returned to the model as a tool response
  (`{ error: message }` with `metadata: { isError: true }`, checked with
  `isToolError(part)` from `'genkit'`) so the model can recover or adapt, while
  the tool span still records the error in traces. Pass `failOnToolError: true`
  to `ai.generate(...)` to discard the round and fail the turn with
  `finishReason: 'failed'` instead.
- **Agents: retry a failed turn with `send({})`.** A failed agent turn throws
  `AgentError` (from `genkit/beta/client`), but the chat has already adopted the
  resume point. `await chat.send({})` re-runs the turn from there:
  ```ts
  try {
    await chat.send('Book the full itinerary.');
  } catch (err) {
    if (err instanceof AgentError) await chat.send({});
    else throw err;
  }
  ```

## Plugin Migrations (Google GenAI and OpenAI)

- **`@genkit-ai/google-genai` unified `googleGenAI()` plugin (v2.x)**:
  - Use `googleGenAI()` for the Gemini Developer API and
    `googleGenAI({ enterprise: true })` (or `GOOGLE_GENAI_USE_ENTERPRISE=true`)
    for Gemini Enterprise Agent Platform (Vertex AI). Actions register under
    `googlegenai/...`; `googleAI()` and `vertexAI()` remain as deprecated
    aliases.
  - On Enterprise / Vertex AI, default `location` is now `'global'` (not
    `'us-central1'`), `GOOGLE_CLOUD_LOCATION` / `GOOGLE_CLOUD_PROJECT` take
    precedence over `GCLOUD_LOCATION` / `GCLOUD_PROJECT`, and an explicit
    `googleAuth` option takes precedence over `GCLOUD_SERVICE_ACCOUNT_CREDS`.
  - Removed outdated config fields: replace `googleSearchRetrieval` and
    `google_search` with `googleSearch`, remove `disableAttribution` and
    `contextCache`, and use `thinkingConfig.thinkingLevel` instead of typed
    `thinkingConfig.thinkingBudget`.
  - Backend mismatches throw early (`INVALID_ARGUMENT` for wrong-backend
    options/config fields, `NOT_FOUND` for wrong-backend models/embedders).
- **`@genkit-ai/openai` renamed from `@genkit-ai/compat-oai` (v2.x)**:
  - Install `@genkit-ai/openai`. Import `openAI` (also the default export) and
    `openAICompatible` from `@genkit-ai/openai` — the `/openai` subpath was
    removed. Other built-in providers live at `@genkit-ai/openai/xai`,
    `@genkit-ai/openai/deepseek`, and `@genkit-ai/openai/mistral`.
  - OpenAI Responses API: Responses-only models (such as `gpt-5.4-pro`,
    `o3-pro`, `gpt-5.3-codex`) automatically route to `/v1/responses` on
    OpenAI's host. Any OpenAI text model can use it via
    `openAI({ transport: 'responses' })`, `openAI.responsesModel('...')`, or
    `config: { transport: 'responses' }` (supports `previousResponseId`,
    `reasoningEffort`, `reasoningSummary`, and OpenAI built-in tools in
    `config.tools`, e.g. `[{ type: 'web_search' }]`).
  - For custom `openAICompatible` endpoints, set `tokenCapField`
    (`'max_tokens'` or `'max_completion_tokens'`) to forward `maxOutputTokens`.
    Refusals map to `finishReason: 'blocked'` with `res.error` set.

## Multimodal and Image Generation

- **Missing responseModalities**: When using image generation models (like
  `gemini-nano-banana-2.1`), you **MUST** specify the response modalities in the
  config.
  ```ts
  config: {
    responseModalities: ["TEXT", "IMAGE"]
  }
  ```
  Failure to do so will result in errors or incorrect output format.

## Audio and Speech Generation

- **Raw PCM Data vs MP3**: Some providers (e.g., Google GenAI) return raw PCM
  data, while others (e.g., OpenAI) return MP3.
  - **DO NOT assume MP3 format.**
  - **DO NOT embed raw PCM in HTML audio tags.**
  - **Action**: Run `genkit docs search "speech audio"` to find
    provider-specific conversion steps (e.g., PCM to WAV).
