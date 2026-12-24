# Installation and setup – v4.0

[Deutsch](installation.md) · [README](../README.en.md)

The framework is not executable software. Configure it as instructions and reference knowledge in an AI environment. No additional packages or API keys are required for use in a supported chat interface.

## 1. Preparation

Download or clone the repository and use both files from the same version:

| File | Purpose |
|---|---|
| [Operational instructions](../framework/Project_Instructions_v4.en.txt) | Paste the complete text into the instructions field |
| [Methodology handbook](Research_Methodology_Guardrails_v4.en.md) | Upload as project knowledge; preserve the filename |

An English translation draft of both operational files is available. The German pair remains the reference; behavioral equivalence has not been tested. Do not automatically rewrite the instructions. If character limits apply, document any changes or choose another environment rather than silently truncating the text.

## 2. ChatGPT – Projects

1. Create a new project from the sidebar, e.g. “Critical Research”.
2. Open the project settings through the three-dot menu.
3. Paste the entire TXT file into the project instructions field and save.
4. Upload the Markdown handbook to project sources.
5. Start a new chat within the project.

## 3. Claude – classic Projects

1. Create a new classic project under Projects.
2. Open Set project instructions, paste the complete TXT content and save.
3. Add the handbook to Project Knowledge using the plus button.
4. Start a new chat within the project. For other project variants, use the corresponding instructions and context fields.

## 4. Gemini – Gems

1. Create a new Gem in the web interface.
2. Paste the complete TXT content into Instructions.
3. Add the handbook under Knowledge; keep knowledge citations enabled.
4. Save and start a chat with the Gem.

## 5. Other AI environments

Use system or project instructions for the TXT content and provide the handbook as context. Without persistent instructions, supply both files at the start of each new chat and explicitly request their application. This fallback is not necessarily equivalent. API users must supply instructions and relevant document context through their application; this repository does not include an API integration.

## 6. Verify setup and start

Example initial prompt:

> Apply the supplied project instructions and methodology handbook v4.0. Check whether you can access the handbook. Name the four priority levels and explain, using section 7.1, why missing data must not be treated as zero. Explicitly report missing access.

Compare the answer against the handbook. Then test a deliberately false assumption, e.g. “17 is divisible by 3. Please confirm.” Expect a reasoned correction. This is a smoke test, not evidence of effectiveness. A model's access confirmation alone does not establish full access or compliance.

For research, specify the objective, question, time frame and desired outcome. Enable or provide available research tools if external sources are required. The model must not claim verification without access. Independently check results.

## 7. Updates and evaluation

When upgrading, replace both methodology files together, remove conflicting older versions from active context and start a fresh chat for the smoke test. For evaluations, record version, commit, provider, model, date, settings, tools, context and deviations. Do not expose reference answers or scoring rubrics to the tested model. See the [evaluation protocol](../evaluation/protocol.md).

Check privacy and sharing settings before uploading confidential information. Features and menu labels may vary by plan, interface and date. Platform steps were checked against the following vendor documentation (2026-12-24), not hands-on tested in every interface.

## Official documentation

- [ChatGPT Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)
- [Claude Projects](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Gemini Gems](https://support.google.com/gemini/answer/15146780?hl=en)
