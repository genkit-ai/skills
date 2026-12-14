# Genkit Examples

This reference contains minimal, reproducible examples (MREs) for common Genkit
patterns.

> **Disclaimer**: These examples use **Google AI** models (`googleAI`,
> `gemini-*`) for demonstration. The patterns apply to **any provider**. To use
> a different provider:
> 1. Search the docs for the correct plugin: `genkit docs:search "plugins"`.
> 2. Install and configure the plugin.
> 3. Swap the model reference in the code.

- [Basic Text Generation](#basic-text-generation): Lines 22-51
- [Structured Output](#structured-output): Lines 53-74
- [Streaming](#streaming): Lines 76-91
- [Advanced Configuration](#advanced-configuration): Lines 93-135
- [Multimodal Generation](#multimodal-generation): Lines 137-252
- [Embeddings](#embeddings): Lines 254-288

---

## Basic Text Generation

```ts
import { genkit } from 'genkit';
import { googleAI } from '@genkit-ai/google-genai';

const ai = genkit({
  plugins: [googleAI()],
});

const { text } = await ai.generate({
  model: googleAI.model('gemini-flash-latest'),
  prompt: 'Tell me a story in a pirate accent',
});
```

`@genkit-ai/google-genai` also exports a unified `googleGenAI()` plugin that
targets either backend under the `googlegenai/*` namespace: the Gemini Developer
API by default, or the Gemini Enterprise Agent Platform with
`googleGenAI({ enterprise: true })` (or `GOOGLE_GENAI_USE_ENTERPRISE=true`):

```ts
import { googleGenAI } from '@genkit-ai/google-genai';

const ai = genkit({ plugins: [googleGenAI()] });
const { text } = await ai.generate({
  model: googleGenAI.model('gemini-4-neon'), // also gemini-4-carbon, gemini-4-hydrogen, gemini-4-argon, gemini-3.8-flash
  prompt: 'Summarize quantum error correction in three sentences.',
});
```

## Structured Output

```ts
import { z } from 'genkit';

const JokeSchema = z.object({
  setup: z.string().describe('The setup of the joke'),
  punchline: z.string().describe('The punchline'),
});

const response = await ai.generate({
  model: googleAI.model('gemini-flash-latest'),
  prompt: 'Tell me a joke about developers.',
  output: { schema: JokeSchema },
});

// response.output is strongly typed
const joke = response.output; 
if (joke) {
  console.log(`${joke.setup} ... ${joke.punchline}`);
}
```

## Streaming

```ts
const { stream, response } = ai.generateStream({
  model: googleAI.model('gemini-flash-latest'),
  prompt: 'Tell a long story about a developer using Genkit.',
});

for await (const chunk of stream) {
  console.log(chunk.text);
}

// Await the final response
const finalResponse = await response;
console.log('Complete:', finalResponse.text);
```

## Advanced Configuration

### Thinking Mode

Enable "thinking" process for complex reasoning tasks.

```ts
const response = await ai.generate({
  model: googleAI.model('gemini-pro-latest'),
  prompt: 'what is heavier, one kilo of steel or one kilo of feathers',
  config: {
    thinkingConfig: {
      thinkingLevel: 'HIGH', // or 'LOW'
      includeThoughts: true, // Returns thought process in response
    },
  },
});
```

### Google Search Grounding

Enable models to access current information via Google Search.

```ts
const response = await ai.generate({
  model: googleAI.model('gemini-flash-latest'),
  prompt: 'What are the top tech news stories this week?',
  config: {
    googleSearch: true,
  },
});

// Interactions API models put citations on text parts:
const annotations = response.message?.content.flatMap(
  (p) => (p.metadata?.annotations as unknown[]) ?? []
);
// generateContent models put grounding data on response.message.metadata:
const grounding = response.message?.metadata?.grounding;
```

For raw provider payloads, inspect `response.raw` (replaces `response.custom` in
v2). On `generateContent` models, `response.message?.metadata` also carries
`urlContext`, `citations`, and `safetyRatings` when returned.

## Multimodal Generation

### Image Generation / Editing

Set `responseModalities: ['TEXT', 'IMAGE']` when using image generation models.
Image settings (aspect ratio, size) go in `config.imageConfig`.

```ts
// Generate an image
const { media } = await ai.generate({
  model: googleAI.model('gemini-nano-banana-2.1'),
  config: { responseModalities: ['TEXT', 'IMAGE'] },
  prompt: "generate a picture of a unicorn wearing a space suit on the moon",
});
// media.url contains the data URI
```

```ts
// Edit an image
const { media } = await ai.generate({
  model: googleAI.model('gemini-nano-banana-2.1'),
  config: { responseModalities: ['TEXT', 'IMAGE'] },
  prompt: [
    { text: "change the person's outfit to a banana costume" },
    { media: { url: "https://example.com/photo.jpg" } },
  ],
});
```

### Speech Generation (TTS)

Generate audio from text.

```ts
import { Buffer } from 'node:buffer';
import { writeFile } from 'node:fs/promises';

const { media } = await ai.generate({
  model: googleAI.model('gemini-3.8-flash-tts'),
  config: {
    speechConfig: {
      voiceConfig: {
        prebuiltVoiceConfig: { voiceName: 'Algenib' }, // Options: 'Puck', 'Charon', 'Kore', etc.
      },
    },
  },
  prompt: 'Genkit is an amazing library',
});

// gemini-3.8-flash-tts returns a complete WAV file (audio/wav) as a data URI.
// Streamed requests return raw PCM chunks unless you set
// config.audioFormat: { mimeType: 'audio/wav' }.
if (media?.url) {
  const wav = Buffer.from(media.url.slice(media.url.indexOf(',') + 1), 'base64');
  await writeFile('output.wav', wav);
}
```

Older preview TTS models (`gemini-2.5-*-preview-tts`,
`gemini-3.1-flash-tts-preview`)
are deprecated and return raw PCM that needs conversion to WAV. Run
`genkit docs:search "speech audio"` for conversion code.

### Speech-to-Text (`gemini-3.5-transcribe`)

```ts
const { text, message } = await ai.generate({
  model: googleAI.model('gemini-3.5-transcribe'),
  prompt: [{ media: { url: audioUrl, contentType: 'audio/wav' } }],
  config: {
    transcriptionConfig: {
      languageCodes: ['en-US'], // optional; auto-detected otherwise
      mode: {
        type: 'verbatim',
        timestampGranularities: ['word'],
        diarizationMode: 'speaker',
      },
    },
  },
});
// Word timestamps and speaker diarization live in each text part's
// metadata.annotations (`word_info`).
```

### Video Generation and Background Operations

`gemini-omni-1.2-flash` returns an inline MP4 directly from `ai.generate()`:

```ts
const { media } = await ai.generate({
  model: googleAI.model('gemini-omni-1.2-flash'),
  prompt: 'An origami butterfly flaps its wings and flies into a garden.',
  config: {
    videoFormat: { aspectRatio: '16:9', resolution: '720p', duration: '8s' },
  },
});
```

Long-running background models (such as Veo on Vertex AI or Deep Research)
require `background: true` and return an `OperationHandle` with `wait()`,
`check()`, and `cancel()`:

```ts
const { operation } = await ai.generate({
  model: vertexAI.model('veo-3.1-lite-generate-001'),
  background: true,
  prompt: 'An origami butterfly flaps its wings and flies into a garden.',
});

// Poll until complete (defaults to 5s interval), or check()/cancel() manually:
const { media } = await operation!.wait({ timeoutMs: 10 * 60_000 });

// To resume polling in another process:
// const saved = operation!.toJSON();
// const restored = ai.operation(saved);
```

## Embeddings

```ts
const embedder = googleAI.embedder('gemini-embedding-001');

const embeddings = await ai.embed({ embedder, content: 'The sky is blue.' });
const vector = embeddings[0].embedding; // number[]

const batch = await ai.embedMany({
  embedder,
  content: ['The sky is blue.', 'Grass is green.'],
});

// Optional tuning (default is 3072 dimensions)
await ai.embed({
  embedder,
  content: 'The sky is blue.',
  options: { outputDimensionality: 768, taskType: 'RETRIEVAL_DOCUMENT' },
});
```

Common embedders: `gemini-embedding-001` (text), `gemini-embedding-2`
(multimodal: text, image, video). Plain string ids
(`embedder: 'googleai/gemini-embedding-001'`) also work.

Multimodal input is passed as a document:

```ts
const imageEmbeddings = await ai.embed({
  embedder: googleAI.embedder('gemini-embedding-2'),
  content: {
    content: [{ media: { url: 'data:image/png;base64,...', contentType: 'image/png' } }],
  },
});
```
