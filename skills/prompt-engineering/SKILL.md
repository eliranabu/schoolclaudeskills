---
name: prompt-engineering
description: >
  Effective prompts for Claude using chain-of-thought, few-shot, and context techniques.
  Activate when designing prompts, optimizing AI outputs, or building LLM pipelines.
origin: SchoolClaude
tools: Read, Write
---

# Prompt Engineering

## When to Activate
- Writing system prompts for Claude-powered features
- Optimizing prompt outputs for quality or cost
- Building few-shot or chain-of-thought pipelines
- Evaluating prompt reliability across edge cases

## Core Patterns

- **Role priming**: Open with `You are an expert [role] who [specific context]` to set expectations
- **Chain-of-thought**: Add `Think step by step before answering` or `<thinking>` XML tags to improve reasoning
- **Few-shot examples**: Provide 2-5 input/output examples before the actual request — dramatically improves format compliance
- **XML structure**: Claude responds better to XML-delimited sections: `<context>`, `<instructions>`, `<output_format>`
- **Negative constraints**: State what NOT to do: "Do not include explanations, only return JSON"
- **Output format spec**: Define exact format with schema or example output in the prompt
- **Temperature vs top-p**: Lower temp (0.1-0.3) for deterministic tasks; higher (0.7-1.0) for creative tasks
- **Prompt caching**: Place stable content (system, context) before dynamic content for cache hits
- **Token budget**: Keep prompts under 2000 tokens for speed; use retrieval for long context
- **Self-consistency**: Run the same prompt 3-5 times and take majority vote for high-stakes decisions

## Example Usage

```xml
<system>
You are a senior TypeScript developer reviewing pull requests.
Always respond in JSON format exactly matching the schema below.
Never include explanations outside the JSON structure.
</system>

<user>
Review this function:
<code>
function add(a, b) { return a + b; }
</code>

<output_format>
{
  "issues": [{"severity": "warn|error|info", "line": number, "message": string}],
  "score": number (0-10),
  "suggestion": string
}
</output_format>
</user>
```

**Few-shot format:**
```
Input: "Fix my bug"
Output: {"clarifying_question": "What error do you see?"}

Input: "Add dark mode"  
Output: {"clarifying_question": null, "task": "implement dark mode toggle"}
```

## Key Principles
1. Be explicit — Claude follows instructions precisely when they are clear
2. Test prompts on edge cases, not just happy paths
3. Iterate systematically — change one variable at a time
4. Shorter prompts + better examples beat longer prompts + vague instructions
5. Cache stable prompt sections to reduce latency and cost
