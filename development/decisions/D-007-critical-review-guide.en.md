# D-007 – User Guide for Critically Reviewing AI Responses

[Deutsch](D-007-critical-review-guide.md) · [Decision log](README.en.md)

## Status
Documentation decision; integration of the user guide supplied as `Kritischer_Umgang_mit_KI.md`. The guide's effectiveness has not been empirically validated. The English version is a translation and has not yet received independent subject-matter review.

## Context
The operational VERITAS guardrails describe the shared methodological approach of humans and AI. A separate, practical guide from the user's perspective was missing: one that helps people check task adherence, completeness, sources, inferences and limitations in concrete AI responses.

## Decision
Add the supplied guide as a supplementary document in `framework/`:
- `Kritischer_Umgang_mit_KI.md` (German version)
- `Critical_Review_of_AI_Responses.en.md` (English translation)

Link both versions from the framework READMEs and language-status page. The guide does not replace the operational instructions or guardrails handbook and does not establish different quality standards.

## Scope
The guide covers task clarification and adherence, omissions and one-sided emphasis, non-leading challenge questions, sycophancy and confirmation bias, source and calculation checks, inference checking, epistemic saturation, evidence status and a compact review routine.

## Alternatives
1. Integrate the content directly into the operational guardrails: rejected because the user guide has a different audience and function.
2. Store it outside the framework: rejected because it directly supports practical use of the framework.
3. Add it as a supplementary guide inside the framework directory: selected.

## Quality and licensing notes
- The German source version is included as a user guide supplied to the project.
- The English version is a translation; subject-matter equivalence and readability still require independent review.
- The repository identifies CC BY-SA 4.0 as its license, to the extent the relevant rights are held for each item. Third-party rights and AI-generated content require separate assessment.
- The guide is a review aid, not a guarantee of accurate AI self-review or error-free results.
- No operational guardrails or v4.0 evaluation criteria have been changed.

## Expected impact and evaluation criteria
The expected benefit is a clearer entry point for users who want to assess AI responses systematically. Comprehensibility, usability, effort, misuse risks and added value over the existing guardrails should be evaluated. No such impact has yet been measured.

## Open items
- Independent subject-matter review of the English translation.
- Terminology review against `GLOSSARY.md`.
- User feedback and possible revision based on documented use cases.
- Clarify and document the rights and authorship basis for all incorporated material.

## Approval
Prepared for documentation integration; human review and commit remain pending.
