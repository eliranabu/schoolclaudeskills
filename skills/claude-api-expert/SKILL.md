---
name: claude-api-expert
description: >
  Claude API, prompt caching, tool use, streaming, and claude-sonnet-4-6 patterns.
  Activate when building with the Anthropic Claude API or SDK.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Claude API Expert

## When to Activate
- Building applications on the Claude API
- Implementing prompt caching for cost reduction
- Setting up tool use / function calling
- Streaming responses in real-time

## Core Patterns

- **Model selection**: `claude-sonnet-4-6` for balanced capability/cost; `claude-opus-4` for complex reasoning; `claude-haiku` for fast classification
- **Prompt caching**: Mark stable content with `cache_control: { type: 'ephemeral' }` — saves 90% on repeated context
- **Tool use**: Define tools with JSON schema; Claude decides when to call; results fed back in tool_result blocks
- **Streaming**: `stream: true` returns `MessageStreamEvent` objects — pipe to client with SSE
- **Context window**: Up to 200K tokens for claude-sonnet-4-6; use summarization for very long conversations
- **System prompt design**: Detailed role + output format specification + examples = best results
- **Temperature**: 0 for deterministic (extraction, structured output); 1 for creative; never > 1
- **Max tokens**: Set explicitly; don't rely on default; too low truncates mid-response
- **Error handling**: 429 rate limit → exponential backoff; 529 overloaded → retry with delay
- **Beta headers**: Enable extended thinking with `anthropic-beta: interleaved-thinking-2025-05-14`

## Example Usage

```typescript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

// Prompt caching for repeated context
const response = await client.messages.create({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  system: [
    {
      type: 'text',
      text: 'You are an expert code reviewer. Your large reference document is below:',
      cache_control: { type: 'ephemeral' } // Cache this stable system prompt
    },
    {
      type: 'text',
      text: largeCodebaseContext, // This + above gets cached
      cache_control: { type: 'ephemeral' }
    }
  ],
  messages: [{ role: 'user', content: 'Review the authentication module' }]
});

// Tool use
const tools = [{
  name: 'search_codebase',
  description: 'Search for patterns or symbols in the codebase',
  input_schema: {
    type: 'object',
    properties: {
      query: { type: 'string', description: 'Search query' },
      file_pattern: { type: 'string', description: 'Glob pattern like *.ts' }
    },
    required: ['query']
  }
}];

// Streaming
const stream = await client.messages.stream({
  model: 'claude-sonnet-4-6',
  max_tokens: 2048,
  messages: [{ role: 'user', content: 'Explain async/await' }]
});

for await (const chunk of stream) {
  if (chunk.type === 'content_block_delta' && chunk.delta.type === 'text_delta') {
    process.stdout.write(chunk.delta.text);
  }
}
```

## Key Principles
1. Prompt caching pays for itself at > 1000 tokens of repeated context — always cache system prompts
2. Tool use is iterative — Claude may call multiple tools before returning final answer
3. Stream long responses — users abandon after 3 seconds of waiting for first token
4. Structure output with XML tags or JSON — Claude follows structured format instructions precisely
5. Rate limits scale with tier — apply for increased limits proactively before launch
