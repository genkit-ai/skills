# Genkit Google GenAI Plugin (`genkit_google_genai`)

The Google AI plugin provides an interface against the official Google AI Gemini
API.

- [Usage](#usage): Lines 18-38
- [Plugin and request options](#plugin-and-request-options): Lines 40-66
- [Model refs and Gemma](#model-refs-and-gemma): Lines 68-84
- [Embeddings](#embeddings): Lines 86-97
- [Config types are provider-prefixed](#config-types-are-provider-prefixed): Lines 99-121
- [Image Generation](#image-generation): Lines 123-150
- [Text-to-Speech (TTS)](#text-to-speech-tts): Lines 152-186
- [Video Generation (Gemini Omni)](#video-generation-gemini-omni): Lines 188-209
- [Speech-to-Text (Transcribe)](#speech-to-text-transcribe): Lines 211-244

---

## Usage

```dart
import 'package:genkit/genkit.dart';
import 'package:genkit_google_genai/genkit_google_genai.dart';

void main() async {
  // Initialize Genkit with the Google AI plugin.
  final ai = Genkit(plugins: [googleAI()]);

  // Generate text
  final response = await ai.generate(
    model: googleAI.gemini('gemini-flash-latest'),
    prompt: 'Tell me a joke about a developer.',
    // Built-in; transient "high demand" errors are common.
    use: [retry()],
  );

  print(response.text);
}
```

## Plugin and request options

```dart
final ai = Genkit(
  plugins: [
    googleAI(
      apiVersion: 'v1', // default: 'v1beta'
      // baseUrl: 'https://my-proxy.example.com', // replaces generativelanguage.googleapis.com
      customHeaders: {'X-My-Header': 'value'},
      experimentalDebugTraces: true, // emits httpRequest trace spans
    ),
  ],
);

final response = await ai.generate(
  model: googleAI.gemini('gemini-3.8-flash'),
  // Request-level apiVersion / baseUrl override the plugin's values.
  config: GeminiOptions(apiVersion: 'v1beta'),
  prompt: 'Tell me a joke.',
);
```

- `customHeaders` throws an `ArgumentError` if you set plugin-managed headers
  (`x-goog-api-key`, `x-goog-api-client`, `Api-Revision`).
- `experimentalDebugTraces: true` records each model API call in an
  `httpRequest` trace span with endpoint, request body, redacted headers, and
  response (`[Streaming Response]` for streamed calls).

## Model refs and Gemma

`googleAI.gemini('<name>')` builds a ref for any Gemini model (including
`gemini-4-carbon`, `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-4-argon`,
`gemini-3.8-flash`, and the `-latest` aliases). Modality-specific handles carry
typed config schemas: `googleAI.geminiImage(...)`, `googleAI.geminiTts(...)`,
`googleAI.geminiVideo(...)`, and `googleAI.geminiTranscribe(...)`. Gemma models
the Gemini API serves have a dedicated `googleAI.gemma('<name>')` alias (it
reads correctly at call sites). Refer to models by name; there are no
`GoogleAiModels` constants.

```dart
final response = await ai.generate(
  model: googleAI.gemma('gemma-4-31b-it'),
  prompt: 'Tell me a joke about a developer.',
);
```

## Embeddings

```dart
final embeddings = await ai.embed(
  embedder: googleAI.textEmbedding('gemini-embedding-001'),
  documents: [
    DocumentData(content: [TextPart(text: 'Hello world')]),
  ],
  // Optional per-request tuning.
  options: GoogleGenAiEmbedderOptions(outputDimensionality: 768),
);
```

## Config types are provider-prefixed

Nested config classes carry a `Gemini` prefix (embedder options use
`GoogleGenAi`). Unprefixed names like `ThinkingConfig` do not exist here.

```dart
config: GeminiOptions(
  // Allowed levels depend on the model ('LOW' is widely supported).
  thinkingConfig: GeminiThinkingConfig(thinkingLevel: 'LOW'),
  safetySettings: [
    GeminiSafetySettings(
      category: 'HARM_CATEGORY_HATE_SPEECH',
      threshold: 'BLOCK_MEDIUM_AND_ABOVE',
    ),
  ],
  googleSearch: GeminiGoogleSearch(),
),
```

Also: `GeminiFunctionCallingConfig`, `GeminiFileSearch`, `GeminiSpeechConfig`,
`GeminiVoiceConfig`, `GeminiPrebuiltVoiceConfig`,
`GeminiMultiSpeakerVoiceConfig`, `GeminiSpeakerVoiceConfig`. The same types are
re-exported by `genkit_vertexai`.

## Image Generation

The plugin also supports image generation models such as
`gemini-3.1-flash-image`.

### Example (Nano Banana)

```dart
// Define an image generation flow
ai.defineFlow(
  name: 'imageGenerator',
  inputSchema: .string(defaultValue: 'A banana riding a bike'),
  outputSchema: Media.$schema,
  fn: (input, context) async {
    final response = await ai.generate(
      model: googleAI.gemini('gemini-3.1-flash-image'),
      prompt: input,
    );
    if (response.media == null) {
      throw Exception('No media generated');
    }
    return response.media!;
  },
);
```

The media (url field) contain base64 encoded data uri. You can decode it and
save it as a file.

## Text-to-Speech (TTS)

You can use text-to-speech models to generate audio from text. The generated
`Media` object will contain base64 encoded PCM audio in its data URI.

```dart
// Define a TTS flow
ai.defineFlow(
  name: 'textToSpeech',
  inputSchema: .string(defaultValue: 'Genkit is an amazing AI framework!'),
  outputSchema: Media.$schema,
  fn: (prompt, _) async {
    final response = await ai.generate(
      model: googleAI.geminiTts('gemini-3.8-flash-tts'),
      prompt: prompt,
      config: GeminiTtsOptions(
        responseModalities: ['AUDIO'],
        speechConfig: GeminiSpeechConfig(
          voiceConfig: GeminiVoiceConfig(
            prebuiltVoiceConfig: GeminiPrebuiltVoiceConfig(voiceName: 'Puck'),
          ),
        ),
      ),
    );
    
    if (response.media != null) {
      return response.media!;
    }
    throw Exception('No audio generated');
  },
);
```

Google AI also supports multi-speaker TTS by configuring a
`MultiSpeakerVoiceConfig` inside `SpeechConfig`.

## Video Generation (Gemini Omni)

`gemini-omni-1.2-flash` returns an inline MP4 directly from `ai.generate()`:

```dart
final response = await ai.generate(
  model: googleAI.geminiVideo('gemini-omni-1.2-flash'),
  prompt: 'An origami butterfly flaps its wings and flies out of the window.',
  config: GeminiVideoOptions(
    videoFormat: GeminiVideoFormat(
      aspectRatio: '16:9',
      resolution: '720p',
      duration: '8s', // 3s to 15s (default 10s)
    ),
  ),
);

final video = response.media;
```

Set `delivery: 'uri'` in `GeminiVideoFormat` (with `store: true`) for large
videos to receive a Files API URI instead of inline data.

## Speech-to-Text (Transcribe)

Use `googleAI.geminiTranscribe('gemini-3.5-transcribe')` with
`GeminiTranscribeOptions`:

```dart
final response = await ai.generate(
  model: googleAI.geminiTranscribe('gemini-3.5-transcribe'),
  messages: [
    Message(
      role: Role.user,
      content: [MediaPart(media: Media(url: audioUrl, contentType: 'audio/wav'))],
    ),
  ],
  config: GeminiTranscribeOptions(
    transcriptionConfig: GeminiTranscriptionConfig(
      languageCodes: ['en-US'], // optional; auto-detected otherwise
      mode: {
        'type': 'verbatim',
        'timestampGranularities': ['word'],
        'diarizationMode': 'speaker',
      },
    ),
  ),
);

final transcript = response.text;
```

With word timestamps or diarization, each word (`text`, `start_offset`,
`end_offset`, `speaker`) is a `word_info` annotation in the text part's
`metadata['annotations']`. `mode` can also be `'smart'` or
`{'type': 'smart', 'sourceText': ...}`; `customVocabulary` cannot be combined
with word timestamps or diarization.
