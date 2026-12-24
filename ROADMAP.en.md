# VERITAS roadmap – English companion (abridged)

[Full German reference](ROADMAP.md). This is an English summary, not a complete translation. 2026-12-24; v4.0; approval pending.

Goal: transparent, bias-aware, self-correcting human–AI research and decision-making; independent assessment of effectiveness, limits, effort and transferability. Distinguish philosophical foundations, operational methodology and human–AI collaboration as a research subject. Novelty and superiority remain open questions; retain negative findings.

| ID | Milestone | Status | Gate |
|---|---|---|---|
| M01 | Reference and architecture audit | prepared | Commit/tag, hashes, instruction/handbook consistency, conflicts, license and risks |
| M02 | Scientific foundations | prepared | Search strategy, selection criteria, literature matrix, counterpositions and differentiation |
| M03 | Pilot evaluation | prepared | A/B/C pilot, calibrated rubric, errors and effort, fixed main protocol |
| M04 | Controlled main study | open | Independent tasks, repetitions, comparison groups, effects, uncertainty and failures |
| M05 | Component optimization | open | Ablations, compact variants, benefit/cost/regression evidence |
| M06 | Human–AI interaction | open | Separate protocol, human learning and decision quality, communication effort, ethics and consent |
| M07 | External validation/publication | open | External criticism, replication materials, publication and AI disclosure requirements |

M03 depends on M01; M04 on M01–03; M05 on M04; M06 on M02/M03; M07 on M04 and M06 for collaboration claims. No fixed dates or version promises.

| Hypothesis | Candidate counterevidence |
|---|---|
| H01: improved epistemic integrity over A/B | no benefit or more unsupported claims |
| H02: relevance and closure reduce objection inflation without losing evidence | missed evidence or higher effort |
| H03: priorities and quality gates improve conflict handling | no consistent benefit in ablation |
| H04: collaboration improves human epistemic progress | no benefit or extra burden |
| H05: pragmatic clarification reduces unjustified position attributions | no benefit, new misattributions or excessive effort |

Not preregistered. Define endpoints, minimum benefit, sample and analysis before main study. Risks: guardrail inflation, simulated verification, bias in evaluation, excessive skepticism or premature closure, version drift and unclear AI contributions. Record actual releases in changelog, reasons in decisions and tests in results. Preserve historical uncertainty; Git history not reviewed. D-005 does not complete M01. Next: M01 and M02, prepare M03.

D-006: license selected; rights review, publication clearance and Git reference remain open. See [decision](development/decisions/D-006-open-science-licensing.en.md). M01 remains open.
