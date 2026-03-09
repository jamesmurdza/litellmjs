# Input Parameters

This document details all supported input parameters and their translation across different LLM providers.

## Table of Contents

- [Overview](#overview)
- [Parameter Reference](#parameter-reference)
- [Provider Parameter Support](#provider-parameter-support)
- [Parameter Details](#parameter-details)

---

## Overview

LiteLLM.js provides a unified interface for calling different LLM providers. It automatically translates OpenAI-style parameters to provider-specific formats where supported.

---

## Parameter Reference

### Completion Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `model` | `string` | Required | Model identifier with optional provider prefix |
| `messages` | `Message[]` | Required | Array of conversation messages |
| `stream` | `boolean` | `false` | Enable streaming responses |
| `temperature` | `number` | Provider default | Sampling temperature (0-2) |
| `max_tokens` | `number` | Provider default | Maximum tokens to generate |
| `top_p` | `number` | Provider default | Nucleus sampling parameter |
| `stop` | `string \| string[]` | None | Stop sequences |
| `n` | `number` | `1` | Number of completions to generate |
| `presence_penalty` | `number` | `0` | Presence penalty (-2.0 to 2.0) |
| `frequency_penalty` | `number` | `0` | Frequency penalty (-2.0 to 2.0) |
| `functions` | `Function[]` | None | Function definitions |
| `function_call` | `string \| object` | None | Function calling behavior |
| `apiKey` | `string` | Env variable | Provider API key |
| `baseUrl` | `string` | Provider default | Custom API endpoint |

### Embedding Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `model` | `string` | Required | Embedding model identifier |
| `input` | `string \| string[]` | Required | Text(s) to embed |
| `apiKey` | `string` | Env variable | Provider API key |
| `baseUrl` | `string` | Provider default | Custom API endpoint |

---

## Provider Parameter Support

### Completion Parameters

This matrix shows which parameters are supported (✅) or not yet implemented (❌) for each provider.

| Provider | temperature | max_tokens | top_p | stream | stop | n | presence_penalty | frequency_penalty | functions | function_call |
|----------|:-----------:|:----------:|:-----:|:------:|:----:|:-:|:----------------:|:-----------------:|:---------:|:-------------:|
| OpenAI | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Anthropic | ❌ | ❌ | ❌ | ✅ | ❌ | - | - | - | - | - |
| Mistral | ❌ | ❌ | ❌ | ✅ | ❌ | - | - | - | - | - |
| Replicate | ❌ | ❌ | ❌ | ✅ | ❌ | - | - | - | - | - |
| Cohere | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | - | - |
| AI21 | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | - | - |
| Ollama | ❌ | ❌ | ❌ | ✅ | ❌ | - | - | ❌ | - | - |
| DeepInfra | ❌ | ❌ | ❌ | ✅ | ❌ | - | - | ❌ | - | - |
| Huggingface | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | - | - | - | - |
| Openrouter | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| VertexAI | ❌ | ❌ | - | ❌ | - | - | - | - | - | - |
| Bedrock | ❌ | ❌ | ❌ | ❌ | ❌ | - | - | - | - | - |
| Sagemaker | ❌ | ❌ | - | ❌ | - | - | - | - | - | - |
| TogetherAI | ❌ | ❌ | ❌ | ❌ | ❌ | - | - | - | - | - |
| AlephAlpha | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | - | - | - | - |
| Palm | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | - | - | - | - |
| NLP Cloud | ❌ | ❌ | ❌ | ❌ | ❌ | - | - | - | - | - |
| Petals | ❌ | ❌ | - | ❌ | - | - | - | - | - | - |

**Legend:**
- ✅ Implemented and working
- ❌ Not yet implemented
- `-` Not applicable or not supported by provider

---

## Parameter Details

### temperature

Controls randomness in the output. Higher values (e.g., 1.0) make output more random, lower values (e.g., 0.1) make it more deterministic.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  temperature: 0.7,  // Balanced creativity
});
```

**Range:** 0 to 2 (OpenAI), varies by provider

### max_tokens

The maximum number of tokens to generate in the completion.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  max_tokens: 500,
});
```

### top_p

Nucleus sampling: considers tokens with top_p probability mass.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  top_p: 0.9,  // Consider top 90% probability mass
});
```

**Range:** 0 to 1

### stream

Enable streaming for real-time response delivery.

```typescript
const stream = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || '');
}
```

### stop

Sequences where the model will stop generating.

```typescript
// Single stop sequence
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  stop: '\n',
});

// Multiple stop sequences
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  stop: ['\n', 'END', '###'],
});
```

### n

Number of completions to generate. Increases token usage proportionally.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  n: 3,  // Generate 3 different completions
});

// Access all completions
response.choices.forEach((choice, index) => {
  console.log(`Completion ${index}: ${choice.message.content}`);
});
```

### presence_penalty

Penalizes new tokens based on whether they appear in the text so far. Increases likelihood of exploring new topics.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  presence_penalty: 0.6,  // Encourage topic diversity
});
```

**Range:** -2.0 to 2.0

### frequency_penalty

Penalizes new tokens based on their existing frequency in the text. Decreases likelihood of repeating the same phrases.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  frequency_penalty: 0.5,  // Reduce repetition
});
```

**Range:** -2.0 to 2.0

### functions

Define functions the model can call. OpenAI-specific feature.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [{ role: 'user', content: 'What is the weather in Boston?' }],
  functions: [
    {
      name: 'get_weather',
      description: 'Get the current weather in a location',
      parameters: {
        type: 'object',
        properties: {
          location: {
            type: 'string',
            description: 'The city and state, e.g. San Francisco, CA',
          },
        },
        required: ['location'],
      },
    },
  ],
});
```

### function_call

Controls how the model responds to function definitions.

```typescript
// Let the model decide
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  functions: [...],
  function_call: 'auto',
});

// Force a specific function
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  functions: [...],
  function_call: { name: 'get_weather' },
});

// Disable function calling
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  functions: [...],
  function_call: 'none',
});
```

### apiKey

Override the API key from environment variables.

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  apiKey: 'sk-custom-key',
});
```

### baseUrl

Use a custom API endpoint (useful for proxies or self-hosted models).

```typescript
const response = await completion({
  model: 'gpt-3.5-turbo',
  messages: [...],
  baseUrl: 'https://my-proxy.example.com/v1',
});
```

---

## Messages Format

### Message Object

```typescript
interface Message {
  role: 'system' | 'user' | 'assistant' | 'function';
  content: string | null;
}
```

### Example Conversation

```typescript
const messages = [
  { role: 'system', content: 'You are a helpful assistant.' },
  { role: 'user', content: 'Hello!' },
  { role: 'assistant', content: 'Hi! How can I help you today?' },
  { role: 'user', content: 'Tell me about TypeScript.' },
];

const response = await completion({
  model: 'gpt-3.5-turbo',
  messages,
});
```

---

## Contributing

If you'd like to help implement parameter support for additional providers, please see our [Contributing Guide](/CONTRIBUTING.md).
