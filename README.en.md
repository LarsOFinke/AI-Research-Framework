# AI Research Framework

**A methodological framework for evidence-based, traceable and bias-aware AI-assisted research.**

[Deutsche Version](README.md) · [Conceptual architecture (German)](docs/architecture.md)

> Seek insights, not ammunition.

## Motivation

Large language models can produce persuasive answers even when claims are poorly supported. Sycophancy, confirmation bias and ambiguous terminology can undermine critical research.

This independent project defines methodological guidelines intended to address these risks in AI-assisted research.

## Methodological approach

| Component | Objective |
| --- | --- |
| Semantic Alignment | Clarify terminology, context and requirements |
| Anti-Sycophancy | Avoid uncritical agreement |
| Bias Prevention | Identify and challenge potential biases |
| Evidence Classification | Distinguish facts, interpretations and hypotheses |
| Quality Gates | Review claims, counterarguments and uncertainties |
| Self-Correction | Revise conclusions when new evidence warrants it |

```mermaid
flowchart TD
    A[Research question] --> B[Clarify terminology and requirements]
    B --> C[Research and analysis]
    C --> D[Evidence and bias review]
    D --> E{Quality review}
    E -->|Revision needed| C
    E -->|Criteria met| F[Result with transparent evidence status]
```

This diagram represents a conceptual workflow, not an automated software pipeline.

## Documentation and usage

- [Methodology handbook](docs/): detailed methodological principles.
- [Project instructions](framework/): operational guidelines for LLM interactions.
- [Conceptual architecture](docs/architecture.md): components and limitations (German).

The project instructions can be supplied as context in a suitable LLM environment. The handbook provides additional guidance. Outputs still require independent verification.

## Relevant skills

Requirements engineering, prompt engineering, analytical thinking, conceptual system design, quality assurance and technical documentation.

## Status and limitations

This is a conceptual documentation project, not standalone executable software. No systematic empirical evaluation demonstrating effectiveness is documented here. The framework cannot guarantee factual accuracy or eliminate bias.

Reproducible evaluation using defined test cases is a potential next step.
