---
name: ai-evaluation
description: >
  LLM evals, red-teaming, benchmarking, RAGAS, and eval harness construction.
  Activate when evaluating LLM outputs, building eval pipelines, or red-teaming AI systems.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# AI Evaluation

## When to Activate
- Building LLM evaluation pipelines
- Red-teaming AI systems for safety
- Evaluating RAG system quality
- Comparing model performance across versions

## Core Patterns

- **Eval types**: Functional (does it work?), Safety (does it harm?), Preference (which is better?), Regression (did it get worse?)
- **RAGAS metrics**: Faithfulness (no hallucination), Answer Relevancy, Context Recall, Context Precision
- **LLM-as-judge**: Use stronger model to evaluate weaker model output — scale evaluation cheaply
- **Golden dataset**: Hand-curated input/output pairs — ground truth for regression testing
- **Human baseline**: Always establish human performance before LLM target — set realistic goals
- **Statistical significance**: N ≥ 100 samples for reliable eval; N ≥ 30 for direction; track confidence intervals
- **Red-teaming categories**: Harmful content, PII extraction, prompt injection, jailbreaks, hallucination induction
- **Hallucination detection**: Fact-checking against retrieved context; SelfCheckGPT; cross-reference multiple completions
- **Evals in CI**: Run eval suite on model/prompt changes — catch regressions before production
- **A/B eval framework**: Run candidate vs baseline on same inputs; measure win rate with statistical test

## Example Usage

```python
# Simple eval harness
import anthropic
from dataclasses import dataclass
from typing import Callable

@dataclass
class EvalCase:
    input: str
    expected: str
    rubric: str

def run_eval(cases: list[EvalCase], fn: Callable, judge_model="claude-sonnet-4-6"):
    client = anthropic.Anthropic()
    results = []

    for case in cases:
        actual = fn(case.input)

        # LLM-as-judge evaluation
        judgment = client.messages.create(
            model=judge_model,
            max_tokens=256,
            messages=[{
                "role": "user",
                "content": f"""
                Evaluate this response against the rubric.
                
                Input: {case.input}
                Expected: {case.expected}
                Actual: {actual}
                Rubric: {case.rubric}
                
                Respond with JSON: {{"score": 0-1, "reasoning": "..."}}
                """
            }]
        )
        results.append({"case": case, "actual": actual, "judgment": judgment.content[0].text})

    scores = [float(r["judgment"].split('"score": ')[1].split(',')[0]) for r in results]
    return {"mean_score": sum(scores)/len(scores), "results": results}
```

## Key Principles
1. Evals without human-verified ground truth are circular — always anchor to human judgment
2. Red-team systematically — category-based approach covers more attack surface than ad-hoc
3. Regression evals in CI are non-negotiable — prompt changes break things silently
4. LLM-as-judge is biased toward longer, confident answers — calibrate with human comparison
5. Publish your eval methodology — reproducibility enables others to trust your benchmarks
