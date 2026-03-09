# Contributing to LiteLLM.js

Thank you for your interest in contributing to LiteLLM.js! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Making Changes](#making-changes)
- [Testing](#testing)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Adding a New Provider](#adding-a-new-provider)
- [Code Style](#code-style)

---

## Code of Conduct

Please be respectful and constructive in all interactions. We welcome contributors of all backgrounds and experience levels.

---

## Getting Started

1. Fork the repository on GitHub
2. Clone your fork locally
3. Set up the development environment
4. Create a branch for your changes
5. Make your changes and test them
6. Submit a pull request

---

## Development Setup

### Prerequisites

- Node.js >= 18 (see `.nvmrc`)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/litellmjs.git
cd litellmjs

# Install dependencies
npm install
```

### Environment Variables

Copy the example environment file and fill in your API keys:

```bash
cp .example.env .env
```

Edit `.env` with your API keys:

```
OPENAI_API_KEY=your-openai-key
ANTHROPIC_API_KEY=your-anthropic-key
COHERE_API_KEY=your-cohere-key
AI21_API_KEY=your-ai21-key
REPLICATE_API_KEY=your-replicate-key
MISTRAL_API_KEY=your-mistral-key
```

---

## Project Structure

```
litellmjs/
├── src/
│   ├── index.ts           # Main exports
│   ├── completion.ts      # Completion function
│   ├── embedding.ts       # Embedding function
│   ├── types.ts           # TypeScript type definitions
│   ├── handlers/          # Provider-specific handlers
│   │   ├── getHandler.ts  # Handler routing logic
│   │   ├── openai.ts      # OpenAI handler
│   │   ├── anthropic.ts   # Anthropic handler
│   │   ├── cohere.ts      # Cohere handler
│   │   ├── ollama.ts      # Ollama handler
│   │   ├── mistral.ts     # Mistral handler
│   │   ├── ai21.ts        # AI21 handler
│   │   ├── replicate.ts   # Replicate handler
│   │   ├── deepinfra.ts   # DeepInfra handler
│   │   └── *Embedding.ts  # Embedding handlers
│   └── utils/             # Utility functions
│       ├── combinePrompts.ts
│       ├── encoders.ts
│       ├── getUnixTimestamp.ts
│       └── toUsage.ts
├── tests/                 # Test files
│   ├── unit/              # Unit tests
│   └── e2e/               # End-to-end tests
├── docs/                  # Documentation
└── dist/                  # Compiled output (generated)
```

---

## Making Changes

### Branch Naming

Use descriptive branch names:

- `feature/add-new-provider`
- `fix/streaming-response-bug`
- `docs/update-readme`

### Commit Messages

Write clear, descriptive commit messages:

```
feat: add support for XYZ provider

- Add XYZ handler with completion support
- Add streaming support for XYZ
- Add unit tests for XYZ handler
```

---

## Testing

### Running Unit Tests

```bash
npm test
```

### Running E2E Tests

E2E tests require valid API keys in your `.env` file:

```bash
npm run test:e2e
```

### Writing Tests

- Place unit tests in `tests/unit/`
- Place E2E tests in `tests/e2e/`
- Use the `@group` annotation for E2E tests:

```typescript
/**
 * @group e2e
 */
describe('Provider E2E Tests', () => {
  // tests here
});
```

---

## Submitting a Pull Request

1. Ensure all tests pass
2. Run the linter: `npm run lint`
3. Update documentation if needed
4. Push your branch to your fork
5. Open a pull request against the `main` branch
6. Describe your changes in the PR description

### PR Checklist

- [ ] Tests pass (`npm test`)
- [ ] Linting passes (`npm run lint`)
- [ ] Documentation updated (if applicable)
- [ ] Types are properly defined
- [ ] Streaming support added (if applicable)

---

## Adding a New Provider

To add support for a new LLM provider:

### 1. Create the Handler

Create a new file in `src/handlers/`:

```typescript
// src/handlers/newprovider.ts
import {
  HandlerParams,
  HandlerParamsNotStreaming,
  HandlerParamsStreaming,
  ResultStreaming,
  ResultNotStreaming,
} from '../types';

export async function NewProviderHandler(
  params: HandlerParamsNotStreaming,
): Promise<ResultNotStreaming>;

export async function NewProviderHandler(
  params: HandlerParamsStreaming,
): Promise<ResultStreaming>;

export async function NewProviderHandler(
  params: HandlerParams,
): Promise<ResultNotStreaming | ResultStreaming>;

export async function NewProviderHandler(
  params: HandlerParams,
): Promise<ResultNotStreaming | ResultStreaming> {
  const apiKey = params.apiKey ?? process.env.NEW_PROVIDER_API_KEY;

  // Initialize provider client
  // Make API call
  // Transform response to consistent format

  if (params.stream) {
    // Return streaming response
    return toStreamingResponse(response);
  }

  return toResponse(response);
}
```

### 2. Register the Handler

Add the handler to `src/completion.ts`:

```typescript
import { NewProviderHandler } from './handlers/newprovider';

export const MODEL_HANDLER_MAPPINGS: Record<string, Handler> = {
  // ... existing handlers
  'newprovider/': NewProviderHandler,
};
```

### 3. Add Embedding Support (Optional)

If the provider supports embeddings, create an embedding handler:

```typescript
// src/handlers/newproviderEmbedding.ts
import { EmbeddingParams, EmbeddingResponse } from '../embedding';

export async function NewProviderEmbeddingHandler(
  params: EmbeddingParams,
): Promise<EmbeddingResponse> {
  // Implementation
}
```

Register in `src/embedding.ts`:

```typescript
import { NewProviderEmbeddingHandler } from './handlers/newproviderEmbedding';

const EMBEDDING_MODEL_HANDLER_MAPPINGS: Record<string, EmbeddingHandler> = {
  // ... existing handlers
  'newprovider/': NewProviderEmbeddingHandler,
};
```

### 4. Add Tests

Create tests for the new provider:

```typescript
// tests/unit/newprovider.test.ts
describe('NewProviderHandler', () => {
  it('should handle basic completion', async () => {
    // Test implementation
  });

  it('should handle streaming', async () => {
    // Test implementation
  });
});
```

### 5. Update Documentation

- Update `README.md` with the new provider
- Update `docs/PROVIDERS.md` with detailed provider docs
- Update `docs/input-params.md` with parameter support

---

## Code Style

### TypeScript

- Use TypeScript for all source files
- Define proper types for all function parameters and return values
- Use interfaces for complex object types

### Linting

We use ESLint with Prettier. Run the linter:

```bash
npm run lint
```

### Formatting

We use Prettier for code formatting. The configuration is in `.prettierrc`.

### Best Practices

- Keep functions small and focused
- Use descriptive variable names
- Add comments for complex logic
- Handle errors appropriately
- Support both streaming and non-streaming responses

---

## Questions?

If you have questions, feel free to:

- Open an issue on GitHub
- Check existing issues for answers
- Review the existing code for examples

Thank you for contributing!
