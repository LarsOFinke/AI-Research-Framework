# Critically Assessing AI Responses

## A practical guide to independently checking, questioning and improving AI-generated answers

**Supplement to the “Shared Research Methodology & Guardrails” of the VERITAS project**

> A convincing answer is not necessarily a good answer. What matters is whether it addresses the actual question, is supported by evidence, considers relevant counterarguments and makes its limitations clear.

## 1. Purpose and mindset

This guide is for people who use AI for research, analysis, discussion, calculations or decision-making. It explains how users can critically assess AI responses, identify weaknesses and request targeted improvements. It is **not a collection of magic prompts** and does not replace independent judgment or source verification.

Core principles:

- AI is a tool and conversational partner, not an authority.
- A fluent, confident or detailed answer is not evidence of correctness.
- Agreement from an AI is not a quality indicator.
- Disagreement is not a quality indicator either; it must be justified.
- The goal is to gain understanding, not to confirm one's position or win an argument.
- Humans remain responsible for statements and decisions they publicly adopt.

The VERITAS research guardrails apply equally to humans and AI. This guide adds the user perspective: **How can the quality of AI work be monitored during a conversation?**

## 2. Before researching: clarify the task and question

Many poor answers originate not in the research itself, but in an unclear or misunderstood task. Before a substantial analysis, clarify as far as necessary:

1. **Goal:** What should the final output be—a fact-check, comparison, causal analysis, calculation, assessment or publication-ready comment?
2. **Core question:** Which specific claim or decision is being examined?
3. **Terms:** Are key terms ambiguous? Which working definitions apply?
4. **Level of analysis:** Individuals, institutions, laws, social practice, historical development or current data?
5. **Time and place:** Which year, period and geographical area?
6. **Criteria:** Against what standard should the answer be assessed?
7. **Output:** What format and level of detail are needed?

Not every question requires a long questionnaire. If only one decisive detail is missing, the AI should ask one focused question. If reasonable assumptions are possible, it can proceed while stating them.

**Useful instruction:**

> First check whether you have understood my core question, key terms, timeframe and level of analysis. State any decisive working assumptions. Ask a question only if missing information could materially change the investigation.

## 3. Check task adherence: did the AI actually answer?

An answer can sound comprehensive and knowledgeable while still missing the task.

Check whether:

- The actual question was answered, rather than a related topic.
- Every explicitly requested sub-question was addressed.
- Important parts of a quotation or argument were omitted.
- The requested output was delivered, rather than merely proposing more steps.
- The answer matches the requested format and intended use.
- Constraints such as “no links”, a particular format or a platform limitation were respected.

### When the AI evades the task or does not reach a result

Identify the gap specifically and request an appropriate interim synthesis.

**Example prompt:**

> You have suggested further checks, but have not delivered the requested result. Summarize what is currently established, distinguish established points from open ones, and provide a reasoned provisional conclusion now. Ask further questions only if a specific missing detail could materially change the result.

Not every follow-up question is evasion. A question is appropriate when a reliable answer is otherwise impossible. The problem arises when the AI repeatedly postpones synthesis or a conclusion despite having enough information.

## 4. Detect omissions and one-sided emphasis

Do not check only whether individual statements are correct. Also assess whether relevant aspects are covered fully and weighted appropriately.

Warning signs include:

- A conspicuous side issue receives extensive attention while the central claim is left unanswered.
- A weak subsidiary claim is refuted while the strongest argument remains untouched.
- A far-reaching conclusion is not tested against its prerequisites.
- Counterpositions are mentioned but not examined in their strongest form actually advanced.
- The AI adopts the framing of the question without examining it.
- An important distinction is missing—for example, theory versus practice, law versus enforcement, or individual cases versus representative data.

### Completeness check

> Break the original statement into its essential sub-claims. Identify which you have addressed and which remain open. Explicitly name omitted aspects and explain why you consider them irrelevant, if applicable. Do not retroactively change the original question.

When analysing comments or debates, the AI should first reconstruct the entire argument: claim, reasons, examples, implicit premises and conclusion. Evaluation should follow only afterwards.

## 5. Challenge the AI without steering it toward a desired answer

Good follow-up questions reveal what has not been adequately examined; they do not prescribe the desired result.

### Four types of control questions

| Type | Purpose | Example |
|---|---|---|
| Comprehension question | Prevent misinterpretation | “Which exact claim are you examining, and how do you define its key terms?” |
| Control question | Check task adherence and completeness | “Which parts of my question have you not answered yet?” |
| Counter-check | Find alternatives and counterevidence | “What is the strongest argument against your current conclusion?” |
| Reflection question | Identify limits and conditions for revision | “What new evidence would change your conclusion?” |

### Particularly useful questions

- Which assumption matters most to your result?
- What weighs most strongly against your conclusion?
- Which alternative explanation also fits the observed facts?
- Have you applied the same evidentiary standards to all positions?
- Which relevant source or type of data is still missing?
- What would actually falsify your assessment?
- Which parts are verified, merely plausible or still open?
- Is another research step likely to affect the decision?

### Beware of suggestive questions

“Are you biased?” can prompt defensiveness and is diagnostically vague. Prefer a verifiable request:

> Check whether your answer omitted relevant arguments, counterevidence or levels of analysis. Examine the strongest counterpositions actually advanced using the same quality standards. Do not claim bias as the cause unless you can substantiate that explanation.

An incomplete answer does not by itself prove bias. First establish the specific omission; its cause is a separate question.

## 6. Check sycophancy and confirmation bias

AI systems may over-adopt a user's assumptions, signal agreement too readily or reproduce the framing supplied to them. Users can unintentionally reinforce this by asking only for confirmation or demanding counterarguments solely against the other side.

Practical safeguards:

1. **Rephrase neutrally:** Ask the AI to restate the question without evaluative framing.
2. **Swap positions:** Ask whether the same assessment would apply if political, personal or institutional roles were reversed.
3. **Test your own assumptions:** Ask for the strongest reasons your starting assumption might be wrong.
4. **Actively seek counterevidence:** Do not ask only for confirming examples.
5. **Do not demand artificial balance:** Equal standards do not mean all positions are equally well supported.
6. **Do not reward agreement:** A justified correction is more valuable than polite affirmation.

**Example prompt:**

> Do not adopt my initial assumptions without checking them. First formulate the core question neutrally. Then examine the strongest arguments both for and against my hypothesis. Weight the results by evidence quality, not by the number of arguments. State explicitly if my initial assumption does not hold.

## 7. Independently check sources, numbers and conclusions

A citation does not automatically make a claim correct. Check whether the source exists, is accessible and actually supports the statement for which it is cited.

### Source checks

- Does the source exist and can it be accessed?
- Was the original source checked, or only a search snippet, abstract or secondary report?
- Are author, title, date, version and location correct?
- Does the passage support the specific claim, or only part of it?
- Is the source suitable for the subject and sufficiently current for the timeframe?
- Are multiple sources independent, or do they repeat the same original report?
- Which conflicts of interest, methodological limits or selection biases matter?

### Numbers and calculations

For material calculations, request:

- Input values and data date.
- Units and denominators.
- Formula used.
- Calculation steps and intermediate results.
- Rounding and assumptions.
- Sensitivity to uncertain inputs.

**Example prompt:**

> Show the calculation in full. State input values, units, formula, intermediate steps and rounding. Independently check the result. Distinguish measurements, assumptions and scenarios. Do not imply more precision than the data support.

### Separate source checking from checking the inference

A source may be represented accurately while the conclusion drawn from it goes too far. Also ask:

> Even if all sources are represented correctly, does your conclusion actually follow from them? Which additional assumptions or causal steps does it require?

## 8. Delegate independent research—with clear limits

It can be useful to let the AI select and sequence further checks. This reduces the user's workload and enables a coherent investigation. Delegation should nevertheless have a clear goal and stopping criteria.

**Example prompt for multi-stage research:**

> Independently carry out the further checks required by the question. Prioritize central claims, examine suitable primary sources, and actively look for relevant counterevidence and alternative explanations. Check numbers and conclusions. Continue until there is a reasoned level of epistemic saturation, not until artificial certainty. Ask follow-up questions only if missing information could materially change the conclusion. Then provide an overall assessment with evidence status, uncertainty and open issues.

### Epistemic saturation instead of an endless loop

Further research is useful when it is likely to:

- Verify or refute a central claim.
- Reduce a decision-relevant uncertainty.
- Examine a substantial counterfinding.
- Correct an identified error.

Further research is not automatically useful merely because another conceivable question remains. Ask the AI to state the expected knowledge gain of another step.

## 9. Classify results correctly

Request a clear distinction between:

- **Verified:** The relevant source was actually checked and supports the claim to the stated extent.
- **Well-supported:** Robust evidence exists, but relevant limitations remain.
- **Contested:** Relevant findings conflict; the relative weight of evidence must be explained.
- **Working hypothesis:** Plausible, but not sufficiently examined.
- **Open / not checked:** Information or checks are missing.
- **Refuted:** Robust counterevidence undermines the specifically formulated claim.

These are qualitative status labels, not mathematical probabilities. Lack of evidence is not automatically refutation.

A good conclusion answers:

1. What can currently be said, and with what degree of confidence?
2. What remains contested or unresolved?
3. Which initial assumptions were retained, refined or rejected?
4. What would change the result?
5. Has the question been examined sufficiently for the current purpose?

## 10. Common misuse

| Misuse | Why it is problematic | Better practice |
|---|---|---|
| “Prove that I am right.” | Encourages confirmation rather than examination. | “Check whether my assumption holds.” |
| “Present both sides as equally strong.” | Creates false balance. | Apply equal standards, but weight evidence differently where warranted. |
| “Research until you are certain.” | Certainty may be impossible with limited data. | Define saturation and uncertainty. |
| “You are biased.” | Claims a cause before examining it. | Identify the specific omission or asymmetric test. |
| Asking ever more counterquestions | Can become objection inflation. | Assess novelty, evidence and relevance in each round. |
| Treating a source list as proof | Sources may be unsuitable or misinterpreted. | Check the original passage and the inference. |
| Publishing AI output without checking | Transfers errors and responsibility. | Personally check key claims, sources and context. |

## 11. Compact review routine before relying on an answer

This checklist is intended for important research and analytical results. Everyday questions do not require every step.

- [ ] **Understanding:** Was my actual question understood correctly?
- [ ] **Task adherence:** Was the requested result delivered?
- [ ] **Completeness:** Were important sub-claims and levels of analysis considered?
- [ ] **Symmetry:** Were relevant positions assessed using comparable standards?
- [ ] **Counter-check:** Were counterevidence and alternative explanations sought?
- [ ] **Sources:** Were key primary sources actually checked?
- [ ] **Inference:** Does the conclusion follow from the evidence, or does it add assumptions?
- [ ] **Uncertainty:** Are open issues and limitations visible?
- [ ] **Self-correction:** Were identified errors explicitly corrected?
- [ ] **Closure:** Is another round likely to produce relevant knowledge?

## 12. Universal prompt for critical self-review

The following prompt can be used after an important AI response. It is a review aid, not a guarantee of accurate self-assessment.

> **Critical self-review**
>
> Independently and critically review your immediately preceding answer:
>
> 1. Did you answer the original question completely?
> 2. Did you omit material arguments, counterpositions or levels of analysis?
> 3. Did you adopt my assumptions without checking them or agree with me too readily?
> 4. Did you genuinely examine the strongest relevant counterarguments?
> 5. Can your sources, numbers and conclusions be checked?
> 6. Which assumptions might be wrong, and what findings would change your result?
> 7. Which statements are verified, well-supported, contested, hypothetical or open?
> 8. Is further research still relevant to the core question or decision?
>
> Correct identified errors directly. Distinguish source findings, interpretation and your own conclusions. Do not invent counterarguments, sources or research actions. Do not create artificial balance or claim certainty unsupported by the evidence. Provide a corrected overall answer and identify remaining limitations.

## 13. Practical examples

The following examples illustrate typical review situations from project work. They are paraphrased, shortened examples, not complete conversation transcripts.

### Example A: A result instead of more questions

**Situation:** The AI repeatedly asks more questions or proposes further checks even though enough information is available for a provisional calculation or assessment.

**Review prompt:**

> You have proposed further checks but have not provided a result. Which data are genuinely indispensable? Otherwise, proceed using transparent assumptions, show the result and identify its uncertainty.

**Lesson:** Independent research must lead to synthesis. Follow-up questions are no substitute for a reasoned result.

### Example B: A material claim was omitted

**Situation:** The AI checks individual facts in a comment but ignores its central forecast or far-reaching conclusion.

**Review prompt:**

> You checked individual aspects but did not address the comment's central conclusion. Reconstruct the complete argument and examine that conclusion against its premises and counterevidence.

**Lesson:** An answer can be correct in individual details and still miss the actual argument.

### Example C: Independent research with a stopping criterion

**Situation:** A controversial topic requires several rounds of research and counter-checking.

**Review prompt:**

> Carry out the necessary checks independently. Examine the strongest relevant positions using the same quality standards and stop when further steps are unlikely to produce substantial additional insight. Provide a reasoned overall assessment and remaining questions.

**Lesson:** Autonomy requires prioritization and stopping criteria—not unlimited activity.

## 14. Relationship to the project guardrails

This guide supplements the document **“Shared Research Methodology & Guardrails.”** It does not replace it or establish different quality standards.

- The guardrails describe the shared methodological approach of humans and AI.
- This guide describes how users can direct and monitor its implementation in conversation.
- The priorities defined there—epistemic integrity, analysis, result quality and communication—remain authoritative.
- The AI must apply the same requirements independently; users should not have to prevent errors through perfect prompts.

**Guiding principle:**

> We seek understanding, not victory. We gather knowledge, not ammunition. A good AI answer is not the one we like best, but the one whose reasoning withstands critical examination.

---

*Document status: Working draft 1.0. Intended as a supplementary user guide. Examples and wording may be improved based on further documented project cases.*
