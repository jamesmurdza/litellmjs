# API Reference

This document provides detailed API reference for LiteLLM.js.

## Table of Contents

- [Installation](#installation)
- [completion()](#completion)
- [embedding()](#embedding)
- [Types](#types)
- [Error Handling](#error-handling)

---

## Installation

```bash
npm install litellm
```

---

## completion()

The main function for generating chat completions across multiple LLM providers.

### Import

```typescript
import { completion } from 'litellm';
```

### Signature

```typescript
function completion(params: HandlerParams): Promise<Result>
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `model` | `string` | Yes | The model identifier (e.g., `'gpt-3.5-turbo'`, `'claude-2'`) |
| `messages` | `Message[]` | Yes | Array of message objects with `role` and `content` |
| `stream` | `boolean` | No | Enable streaming responses (default: `false`) |
| `temperature` | `number` | No | Sampling temperature (0-2) |
| `max_tokens` | `number` | No | Maximum tokens to generate |
| `top_p` | `number` | No | Nucleus sampling parameter |
| `stop` | `string \| string[]` | No | Stop sequences |
| `n` | `number` | No | Number of completions to generate |
| `presence_penalty` | `number` | No | Presence penalty (-2.0 to 2.0) |
| `frequency_penalty` | `number` | No | Frequency penalty (-2.0 to 2.0) |
| `functions` | `Function[]` | No | Function definitions for function calling |
| `function_call` | `'none' \| 'auto' \| object` | No | Controls function calling behavior |
| `apiKey` | `string` | No | API key (overrides environment variable) |
| `baseUrl` | `string` | No | Custom base URL for API requests |

### Message Object

```typescript
interface Message {
  role: 'system' | 'user' | 'assistant' | 'function';
  content: string | null;
}
```

### Examples

#### Basic Completion

```typescript
import { completion } from 'litellm';

// Set API key via environment variable
process.env['OPENAI_API_KEY'] = 'your-openai-key';

const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [
    { role: 'system', content: 'You are a helpful assistant.' },
    { role: 'user', content: 'Hello, how are you?' }
  ],
});

console.log(response.choices[0].message.content);
```

#### Streaming Completion

```typescript
import { completion } from 'litellm';

const stream = await completion({
  model: 'gpt-3.5-turbo',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true
});

for await (const chunk of stream) {
  const content = chunk.choices[0]?.delta?.content;
  if (content) {
    process.stdout.write(content);
  }
}
```

#### With Custom Parameters

```typescript
const response = await completion({
  model: 'gpt-4',
  messages: [{ role: 'user', content: 'Write a haiku.' }],
  temperature: 0.7,
  max_tokens: 100,
  top_p: 0.9,
});
```

#### Using Different Providers

```typescript
// OpenAI
const openaiResponse = await completion({
  model: 'gpt-3.5-turbo',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Anthropic
const anthropicResponse = await completion({
  model: 'claude-2',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Ollama (local)
const ollamaResponse = await completion({
  model: 'ollama/llama2',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Mistral
const mistralResponse = await completion({
  model: 'mistral/mistral-tiny',
  messages: [{ role: 'user', content: 'Hello!' }],
});
```

#### With Custom API Key

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [{ role: 'user', content: 'Hello!' }],
  apiKey: 'sk-your-custom-key',
});
```

#### With Custom Base URL

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [{ role: 'user', content: 'Hello!' }],
  baseUrl: 'https://your-proxy.example.com/v1',
});
```

### Response Object

```typescript
interface ConsistentResponse {
  choices: ConsistentResponseChoice[];
  model?: string;
  created?: number;
  usage?: ConsistentResponseUsage;
}

interface ConsistentResponseChoice {
  finish_reason: 'stop' | 'length' | 'function_call' | 'content_filter' | null;
  index: number;
  message: {
    role: string | null | undefined;
    content: string | null | undefined;
    function_call?: {
      arguments: string;
      name: string;
    };
  };
}

interface ConsistentResponseUsage {
  prompt_tokens: number;
  completion_tokens: number;
  total_tokens: number;
}
```

---

## embedding()

Generate embeddings for text using various embedding models.

### Import

```typescript
import { embedding } from 'litellm';
```

### Signature

```typescript
function embedding(params: EmbeddingParams): Promise<EmbeddingResponse>
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `model` | `string` | Yes | The embedding model identifier |
| `input` | `string \| string[]` | Yes | Text(s) to embed |
| `apiKey` | `string` | No | API key (overrides environment variable) |
| `baseUrl` | `string` | No | Custom base URL for API requests |

### Examples

#### Single Text Embedding

```typescript
import { embedding } from 'litellm';

const response = await embedding({
  model: 'text-embedding-ada-002',
  input: 'Hello, world!',
});

console.log(response.data[0].embedding);
// [0.0023064255, -0.009327292, ...]
```

#### Multiple Text Embeddings

```typescript
const response = await embedding({
  model: 'text-embedding-ada-002',
  input: ['Hello, world!', 'How are you?'],
});

response.data.forEach((item, index) => {
  console.log(`Embedding ${index}:`, item.embedding.length, 'dimensions');
});
```

#### Using Ollama Embeddings

```typescript
const response = await embedding({
  model: 'ollama/nomic-embed-text',
  input: 'Hello, world!',
  baseUrl: 'http://localhost:11434',
});
```

#### Using Mistral Embeddings

```typescript
const response = await embedding({
  model: 'mistral/mistral-embed',
  input: 'Hello, world!',
});
```

### Response Object

```typescript
interface EmbeddingResponse {
  usage?: {
    prompt_tokens: number;
    total_tokens: number;
  };
  model: string;
  data: EmbeddingObject[];
}

interface EmbeddingObject {
  embedding: number[];
  index: number;
}
```

---

## Types

### HandlerParams

```typescript
interface HandlerParamsBase {
  model: string;
  messages: Message[];
  stream?: boolean | null;
  baseUrl?: string;
  temperature?: number | null;
  top_p?: number | null;
  stop?: string | null | string[];
  presence_penalty?: number | null;
  n?: number | null;
  max_tokens?: number | null;
  apiKey?: string;
  functions?: Function[];
  function_call?: 'none' | 'auto' | { name: string };
}
```

### Message

```typescript
interface Message {
  role: 'system' | 'user' | 'assistant' | 'function';
  content: string | null;
}
```

### Result Types

```typescript
// Non-streaming result
type ResultNotStreaming = ConsistentResponse;

// Streaming result
type ResultStreaming = AsyncIterable<StreamingChunk>;

// Combined result type
type Result = ResultNotStreaming | ResultStreaming;
```

---

## Error Handling

LiteLLM.js throws errors when:

1. **Model not supported**: When the specified model doesn't have a handler

```typescript
try {
  await completion({
    model: 'unsupported-model',
    messages: [{ role: 'user', content: 'Hello!' }],
  });
} catch (error) {
  // Error: Model: unsupported-model not supported. Cannot find a handler.
}
```

2. **API errors**: Provider-specific API errors are passed through

```typescript
try {
  await completion({
    model: 'gpt-3.5-turbo',
    messages: [{ role: 'user', content: 'Hello!' }],
    apiKey: 'invalid-key',
  });
} catch (error) {
  // OpenAI API error with details
}
```

### Best Practices

```typescript
import { completion } from 'litellm';

async function safeCompletion(messages) {
  try {
    const response = await completion({
      model: 'gpt-3.5-turbo',
      messages,
    });
    return response;
  } catch (error) {
    if (error.message.includes('not supported')) {
      console.error('Model not supported:', error.message);
    } else if (error.response) {
      console.error('API error:', error.response.status, error.response.data);
    } else {
      console.error('Unexpected error:', error);
    }
    throw error;
  }
}
```

---

## Environment Variables

LiteLLM.js uses environment variables for API keys:

| Variable | Provider |
|----------|----------|
| `OPENAI_API_KEY` | OpenAI |
| `ANTHROPIC_API_KEY` | Anthropic |
| `COHERE_API_KEY` | Cohere |
| `AI21_API_KEY` | AI21 |
| `REPLICATE_API_KEY` | Replicate |
| `MISTRAL_API_KEY` | Mistral |

You can also pass API keys directly in the function parameters using the `apiKey` option.
