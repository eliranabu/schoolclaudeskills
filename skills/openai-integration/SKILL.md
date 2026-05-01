---
name: openai-integration
description: >
  GPT-4o, embeddings, function calling, and Assistants API patterns.
  Activate when integrating OpenAI APIs into applications.
origin: SchoolClaude
tools: Read, Write, Edit
---

# OpenAI Integration

## When to Activate
- Integrating GPT-4o into an application
- Building with OpenAI embeddings
- Implementing function/tool calling
- Using the Assistants API for threaded conversations

## Core Patterns

- **Model selection**: `gpt-4o` for vision+text; `gpt-4o-mini` for cost-effective tasks; `o3` for complex reasoning
- **Structured output**: `response_format: { type: 'json_schema', json_schema: { schema } }` — guaranteed JSON
- **Function calling**: Define tools with JSON schema; model returns `tool_calls`; execute; feed back results
- **Embeddings**: `text-embedding-3-small` (1536d) and `text-embedding-3-large` (3072d) with dimension reduction
- **Assistants API**: Thread-based conversation with persistent memory; file uploads; code interpreter
- **Streaming**: `stream: true` with async iteration over `ChatCompletionChunk` events
- **Vision input**: Pass image as URL or base64 in message content array alongside text
- **Token counting**: `tiktoken` library for accurate token counting before API call
- **Batch API**: Up to 50% cost reduction for non-realtime workloads — results within 24h
- **Moderation API**: Screen user content before processing — free API for content policy compliance

## Example Usage

```typescript
import OpenAI from 'openai';

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// Structured output
const response = await openai.beta.chat.completions.parse({
  model: 'gpt-4o',
  messages: [{ role: 'user', content: 'Extract: John Doe, age 30, engineer' }],
  response_format: {
    type: 'json_schema',
    json_schema: {
      name: 'Person',
      schema: {
        type: 'object',
        properties: {
          name: { type: 'string' },
          age: { type: 'number' },
          occupation: { type: 'string' }
        },
        required: ['name', 'age', 'occupation']
      }
    }
  }
});

const person = response.choices[0].message.parsed;

// Vision
const visionResponse = await openai.chat.completions.create({
  model: 'gpt-4o',
  messages: [{
    role: 'user',
    content: [
      { type: 'text', text: 'What is in this image?' },
      { type: 'image_url', image_url: { url: 'https://example.com/image.jpg' } }
    ]
  }]
});
```

## Key Principles
1. Always handle rate limits with exponential backoff — production apps will hit them
2. Use `gpt-4o-mini` for first pass filtering; only route complex cases to full `gpt-4o`
3. Structured output guarantees JSON schema compliance — don't use `json_mode` for strict schemas
4. Streaming improves perceived performance — always stream for chat interfaces
5. Cost monitoring is mandatory — unbounded token usage will surprise you at billing time
