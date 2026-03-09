# Provider Guide

This document provides detailed information about each supported LLM provider in LiteLLM.js.

## Table of Contents

- [OpenAI](#openai)
- [Anthropic](#anthropic)
- [Cohere](#cohere)
- [Ollama](#ollama)
- [Mistral](#mistral)
- [AI21](#ai21)
- [Replicate](#replicate)
- [DeepInfra](#deepinfra)

---

## OpenAI

OpenAI is the primary supported provider with full feature support.

### Setup

```bash
export OPENAI_API_KEY="your-api-key"
```

Or pass directly:

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  apiKey: 'your-api-key',
});
```

### Supported Models

| Model | Completion | Streaming | Embedding |
|-------|------------|-----------|-----------|
| `gpt-4` | ✅ | ✅ | - |
| `gpt-4-turbo` | ✅ | ✅ | - |
| `gpt-3.5-turbo` | ✅ | ✅ | - |
| `text-embedding-ada-002` | - | - | ✅ |
| `text-embedding-3-small` | - | - | ✅ |
| `text-embedding-3-large` | - | - | ✅ |

### Model Prefix

Models starting with `gpt-` or `openai/` are routed to the OpenAI handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// With all parameters
const response = await completion({
  model: 'gpt-4',
  messages: [
    { role: 'system', content: 'You are a helpful assistant.' },
    { role: 'user', content: 'Explain quantum computing.' }
  ],
  temperature: 0.7,
  max_tokens: 500,
  top_p: 0.9,
  presence_penalty: 0.1,
  frequency_penalty: 0.1,
});

// Streaming
const stream = await completion({
  model: 'gpt-3.5-turbo',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});

// Embeddings
const embeddings = await embedding({
  model: 'text-embedding-ada-002',
  input: 'Hello, world!',
});
```

### Custom Base URL

Use a custom OpenAI-compatible endpoint:

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  baseUrl: 'https://your-proxy.example.com/v1',
});
```

---

## Anthropic

Support for Claude models from Anthropic.

### Setup

```bash
export ANTHROPIC_API_KEY="your-api-key"
```

### Supported Models

| Model | Completion | Streaming |
|-------|------------|-----------|
| `claude-2` | ✅ | ✅ |
| `claude-2.1` | ✅ | ✅ |
| `claude-instant-1` | ✅ | ✅ |
| `claude-instant-1.2` | ✅ | ✅ |

### Model Prefix

Models starting with `claude-` are routed to the Anthropic handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'claude-2',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Streaming
const stream = await completion({
  model: 'claude-2',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

### Notes

- Anthropic uses a different prompt format internally (Human/Assistant format)
- LiteLLM.js automatically converts the standard message format to Anthropic's format
- Token usage is estimated using tiktoken

---

## Cohere

Support for Cohere's Command models.

### Setup

```bash
export COHERE_API_KEY="your-api-key"
```

### Supported Models

| Model | Completion | Streaming |
|-------|------------|-----------|
| `command` | ✅ | ✅ |
| `command-light` | ✅ | ✅ |
| `command-nightly` | ✅ | ✅ |

### Model Prefix

Models starting with `command` are routed to the Cohere handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'command',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Streaming
const stream = await completion({
  model: 'command',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});
```

---

## Ollama

Support for locally-running Ollama models.

### Setup

1. Install Ollama: https://ollama.ai/
2. Pull a model: `ollama pull llama2`
3. Start Ollama server (default: http://localhost:11434)

### Supported Models

Any model available in Ollama can be used with the `ollama/` prefix.

| Model | Completion | Streaming | Embedding |
|-------|------------|-----------|-----------|
| `ollama/llama2` | ✅ | ✅ | - |
| `ollama/mistral` | ✅ | ✅ | - |
| `ollama/codellama` | ✅ | ✅ | - |
| `ollama/nomic-embed-text` | - | - | ✅ |

### Model Prefix

Models starting with `ollama/` are routed to the Ollama handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'ollama/llama2',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// With custom base URL
const response = await completion({
  model: 'ollama/mistral',
  messages: [{ role: 'user', content: 'Hello!' }],
  baseUrl: 'http://localhost:11434',
});

// Streaming
const stream = await completion({
  model: 'ollama/llama2',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});

// Embeddings
const embeddings = await embedding({
  model: 'ollama/nomic-embed-text',
  input: 'Hello, world!',
});
```

---

## Mistral

Support for Mistral AI models.

### Setup

```bash
export MISTRAL_API_KEY="your-api-key"
```

### Supported Models

| Model | Completion | Streaming | Embedding |
|-------|------------|-----------|-----------|
| `mistral/mistral-tiny` | ✅ | ✅ | - |
| `mistral/mistral-small` | ✅ | ✅ | - |
| `mistral/mistral-medium` | ✅ | ✅ | - |
| `mistral/mistral-embed` | - | - | ✅ |

### Model Prefix

Models starting with `mistral/` are routed to the Mistral handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'mistral/mistral-small',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Streaming
const stream = await completion({
  model: 'mistral/mistral-tiny',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});

// Embeddings
const embeddings = await embedding({
  model: 'mistral/mistral-embed',
  input: 'Hello, world!',
});
```

---

## AI21

Support for AI21's Jurassic-2 models.

### Setup

```bash
export AI21_API_KEY="your-api-key"
```

### Supported Models

| Model | Completion | Streaming |
|-------|------------|-----------|
| `j2-ultra` | ✅ | ✅ |
| `j2-mid` | ✅ | ✅ |
| `j2-light` | ✅ | ✅ |

### Model Prefix

Models starting with `j2-` are routed to the AI21 handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'j2-mid',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Streaming
const stream = await completion({
  model: 'j2-mid',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});
```

---

## Replicate

Support for models hosted on Replicate.

### Setup

```bash
export REPLICATE_API_KEY="your-api-key"
```

### Model Naming

Use the format `replicate/owner/model-name:version` or `replicate/owner/model-name`.

### Model Prefix

Models starting with `replicate/` are routed to the Replicate handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'replicate/meta/llama-2-70b-chat',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Streaming
const stream = await completion({
  model: 'replicate/meta/llama-2-70b-chat',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});
```

---

## DeepInfra

Support for models hosted on DeepInfra.

### Setup

```bash
export DEEPINFRA_API_KEY="your-api-key"
```

### Model Prefix

Models starting with `deepinfra/` are routed to the DeepInfra handler.

### Examples

```typescript
// Basic completion
const response = await completion({
  model: 'deepinfra/meta-llama/Llama-2-70b-chat-hf',
  messages: [{ role: 'user', content: 'Hello!' }],
});

// Streaming
const stream = await completion({
  model: 'deepinfra/meta-llama/Llama-2-70b-chat-hf',
  messages: [{ role: 'user', content: 'Tell me a story.' }],
  stream: true,
});
```

---

## Adding Custom Providers

LiteLLM.js is designed to be extensible. If you need to add support for a custom provider, you can create a handler following the existing pattern:

```typescript
import { HandlerParams, ResultNotStreaming, ResultStreaming } from 'litellm';

export async function CustomHandler(
  params: HandlerParams
): Promise<ResultNotStreaming | ResultStreaming> {
  // Implementation here
}
```

See the source code in `src/handlers/` for examples.

---

## Provider Comparison

| Feature | OpenAI | Anthropic | Cohere | Ollama | Mistral | AI21 | Replicate | DeepInfra |
|---------|--------|-----------|--------|--------|---------|------|-----------|-----------|
| Completion | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Streaming | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Embedding | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Local | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Custom URL | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
