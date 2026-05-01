---
name: ai-agent-builder
description: >
  Multi-agent systems, tool orchestration, MCP servers, and agentic loops.
  Activate when building AI agents, multi-agent workflows, or MCP integrations.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# AI Agent Builder

## When to Activate
- Building autonomous AI agents
- Creating multi-agent orchestration systems
- Implementing MCP (Model Context Protocol) servers
- Designing agentic loops with tools

## Core Patterns

- **Orchestrator-subagent**: Main agent decomposes task; subagents execute specialized steps; orchestrator synthesizes
- **Tool design**: Each tool does one thing well; clear input schema; always return structured output
- **Agentic loop**: LLM → tool call → tool result → LLM → ... → final answer; max iteration limit required
- **Error recovery**: If tool fails, agent retries with different approach — include retry logic in tool wrapper
- **State persistence**: Checkpointing agent state to resume interrupted long-running tasks
- **Human-in-the-loop**: Confirm destructive actions; require approval at key decision points
- **MCP server**: Expose tools via stdio or HTTP; follow MCP protocol schema exactly
- **Context management**: Summarize completed steps to prevent context overflow in long tasks
- **Parallel execution**: Independent subtasks run concurrently; dependencies serialized — reduce wall-clock time
- **Eval harness**: Test agents on benchmark tasks with deterministic scoring — required before production

## Example Usage

```typescript
// Simple agentic loop with Claude
async function runAgent(task: string, tools: Tool[], maxIterations = 10) {
  const messages: Message[] = [{ role: 'user', content: task }];
  let iterations = 0;

  while (iterations < maxIterations) {
    const response = await claude.messages.create({
      model: 'claude-sonnet-4-6',
      max_tokens: 4096,
      tools,
      messages
    });

    if (response.stop_reason === 'end_turn') {
      return response.content.find(b => b.type === 'text')?.text;
    }

    if (response.stop_reason === 'tool_use') {
      const toolUses = response.content.filter(b => b.type === 'tool_use');
      const toolResults = await Promise.all(
        toolUses.map(async (tu) => {
          const result = await executeTool(tu.name, tu.input);
          return { type: 'tool_result', tool_use_id: tu.id, content: JSON.stringify(result) };
        })
      );

      messages.push({ role: 'assistant', content: response.content });
      messages.push({ role: 'user', content: toolResults });
    }

    iterations++;
  }

  throw new Error(`Agent exceeded max iterations (${maxIterations})`);
}
```

## Key Principles
1. Always set max iteration limits — unbounded loops are production incidents waiting to happen
2. Log every tool call and result — agentic debugging requires full trace visibility
3. Human-in-the-loop for irreversible actions — delete, send, publish require confirmation
4. Parallelize independent subtasks — sequential-only agents are 3-10× slower than necessary
5. Test with adversarial inputs — malicious tool results can manipulate agent behavior (prompt injection)
