# Human Writing Style Guide for Agents

A practical, brand-neutral set of writing principles for people and AI systems that want clear, natural, credible prose.

This resource **supplements an existing brand voice, editorial policy, or style guide**. It does not prescribe one universal personality, level of formality, vocabulary, or house style. A financial institution, technical team, nonprofit, public agency, and consumer brand should be able to use it alongside its own guidance.

## Why I created this

AI agents can be helpful tools for writing, but they need guardrails to avoid the common (and annoying) patterns most LLMs fall into. Peter Yang's [no-ai-slop](https://github.com/petergyang/no-ai-slop) skill has been super helpful for this, but I often found it too strict about terms and patterns that have a legitimate place in good human writing. I also wanted a skill that would work alongside my business's brand voice and style guide, so I created the Human Writing Style Guide for Agents.

## The guiding principle

> Write to communicate, not to impress. Use natural language, express ideas directly, and let the substance of the writing speak for itself. Avoid unnecessary rhetorical flourishes, artificial emphasis, and predictable writing formulas. Good writing does not need to call attention to itself.

Natural writing can be formal, technical, precise, warm, concise, detailed, or conversational. The goal is to remove habits that make writing feel formulaic or inflated without making every writer sound alike.

## Files in this repository

- [`HUMAN_WRITING_STYLE_GUIDE.md`](skills/human-writing-style/references/HUMAN_WRITING_STYLE_GUIDE.md) — full principles and additional pattern guidance.
- [`AGENT_INSTRUCTIONS.md`](AGENT_INSTRUCTIONS.md) — concise instructions with separate Edit and Detect workflows.
- [`EDITORIAL_CHECKLIST.md`](skills/human-writing-style/references/EDITORIAL_CHECKLIST.md) — pass/fail quality review.
- [`EXAMPLES.md`](skills/human-writing-style/references/EXAMPLES.md) — context-sensitive examples.
- [`AGENTS.md`](AGENTS.md) — entry point for agents that recognize this convention.
- [`skills/human-writing-style/SKILL.md`](skills/human-writing-style/SKILL.md) — installable Agent Skills package.
- [`skills/human-writing-style/references/evaluation.md`](skills/human-writing-style/references/evaluation.md) — detailed pass/fail evaluation.
- [`skills/human-writing-style/references/LEARNING_FROM_EDITS.md`](skills/human-writing-style/references/LEARNING_FROM_EDITS.md) — how the agent learns from your edits and keeps a voice profile.
- [`ALWAYS_ON_INSTRUCTIONS.md`](ALWAYS_ON_INSTRUCTIONS.md) — text to paste into your agent's instructions so the guide applies to every writing task.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — contribution guidance.
- [`CHANGELOG.md`](CHANGELOG.md) — project history.
- [`LICENSE`](LICENSE) — Creative Commons Attribution 4.0 International for the written material.

## How to use it

### For people

Read the full guide for its principles. Use the examples to see how they apply and the editorial checklist when reviewing important or externally published writing. Adapt the guidance to your audience, organization, and existing editorial standards.

### For AI agents

Choose the integration method that fits your environment.

#### Option 1: Install the skill

The skill follows the [Agent Skills](https://agentskills.io/) format. In environments that support the Skills CLI, install it with:

```bash
npx skills add Darren-Austin/human-writing-style-guide-for-agents --skill human-writing-style --global
```

The skill provides two workflows:

- **Edit:** revise a draft with the minimum effective changes, preserve the author's voice, and evaluate the result.
- **Detect:** report specific patterns with short quotations and explanations, without rewriting or guessing whether AI wrote the text.

The Skills CLI and each agent have their own compatibility and discovery requirements. See the [Skills CLI documentation](https://github.com/vercel-labs/skills) and your agent's documentation if the command is not supported.

To see which version you have, ask your agent or look for the version number near the top of the installed `SKILL.md`. Copies from v1.2.0 or earlier have no number. Compare yours with the [latest release](https://github.com/Darren-Austin/human-writing-style-guide-for-agents/releases/latest). Publishing a release does not update installed copies, so reinstall the skill to get a newer version.

#### Option 2: Add the guide to a project repository

For coding agents that recognize `AGENTS.md`:

1. Copy `AGENTS.md` into the root of your project.
2. Copy `AGENT_INSTRUCTIONS.md` and the `skills/human-writing-style/` folder into the project, keeping the same paths.
3. Keep the files together so the agent can consult the full guidance.

#### Option 3: Configure an agent manually

For tools that support persistent instructions or project knowledge:

1. Add the contents of `AGENT_INSTRUCTIONS.md` to the agent's instruction field. If the field is too short for it, use Text B in [`ALWAYS_ON_INSTRUCTIONS.md`](ALWAYS_ON_INSTRUCTIONS.md).
2. Make the full guide, checklist, and examples available as reference files.
3. Ask the agent to use Edit when you request a revision and Detect when you request an assessment without changes.

#### Option 4: Reference the guide from existing instructions

If your agent already has project-level instructions, add a directive rather than replacing them:

> Apply the Human Writing Style Guide for Agents as a supplement to the existing brand voice and project instructions. Use the Edit workflow when asked to revise text and the Detect workflow when asked to assess text without changing it. Consult the full guide and examples, and evaluate edited work using the editorial checklist. Preserve the author's voice and do not mechanically rewrite acceptable prose.

### Apply it to every writing task

Agents decide when to use a skill, so they may sometimes skip it. If you want the guide applied whenever you ask for writing, paste a short text into your Claude, ChatGPT, or other agent's instructions. [`ALWAYS_ON_INSTRUCTIONS.md`](ALWAYS_ON_INSTRUCTIONS.md) has one version for people who installed the skill and one for people who cannot, and shows where each product keeps this setting.

### Working with an existing brand voice

Your brand guide defines how your organization communicates. This guide adds editorial guidance for avoiding formulaic, artificial, or unnecessarily theatrical writing habits. Follow the precedence rules in `AGENT_INSTRUCTIONS.md` when instructions differ.

## Edit and Detect

**Edit** is for drafting, rewriting, polishing, or revising. The agent makes the minimum effective changes, preserves the writer's voice and supported meaning, and evaluates the result before returning it.

**Detect** is for audits and assessments. The agent identifies patterns with quotations and explanations but does not rewrite the text, assign an AI-authorship score, or claim that style proves authorship.

## Editing levels

Name a level when you ask for an edit, such as “do a light edit of this memo.”

- **Light:** Priority 1 patterns and errors only. Priority 1 includes overclaims, such as an unsupported “the only” or “the best.”
- **Standard (default):** also fixes Priority 2 patterns that repeat, distract, or overstate the evidence.
- **Thorough:** also tightens structure, repetition, and flow throughout.

At every level, the agent reports any overclaim it narrowed, and any Priority 1 pattern it kept and why.

When a document changes after a review, ask the agent to recheck it. It reviews the new and changed sections, checks whether earlier findings were resolved, and looks for patterns that now repeat across the whole piece.

## Learning from your edits

The agent can learn how you write from the changes you make after a review.

1. **Finish the document.** If you edit it somewhere the agent can open, such as a shared artifact or a connected folder, save your changes there. Otherwise, the agent asks you to share your final version.
2. **The agent compares the versions.** It looks for style changes you made more than once and sets aside factual corrections and one-off changes.
3. **You choose what it remembers.** It suggests preferences, such as “uses contractions in customer emails,” and saves only the ones you approve.

Approved preferences go into a voice profile that the agent reads before later reviews. The profile is yours: it is saved in the agent's memory or in a file you control, and you can change or delete it. If your agent cannot save files or memories, it gives you the profile to keep and attach next time.

If you leave an AI writing pattern in your final version, the agent does not treat it as your preference, and later reviews still flag it. If you tell the agent that a pattern is deliberate, it can leave the pattern in place, but it still mentions it.

Most agents see your saved edits only when they next open the document, so ask for another look when you finish. Some apps do not show the agent your edits at all; in that case, paste the final version into the chat. To turn this off, tell the agent not to learn from your edits.

## Priority model

1. **Avoid:** patterns that reliably make writing sound artificial, theatrical, or condescending, or that claim more than the evidence supports.
2. **Use selectively:** legitimate techniques that become distracting through repetition or unnecessary use.
3. **Follow context and house style:** choices determined by author, audience, subject, brand, and format. Words such as “robust,” “landscape,” “leverage,” “underscore,” “foster,” and “compelling” are not prohibited; judge them by meaning and use.

The purpose is to improve writing without replacing one formula with another.

## For contributors

Use the **Suggest an Improvement** issue form to propose clarifications, examples, corrections, or new patterns. Specific examples and proposed wording are especially helpful.

## Attribution

Some of the AI writing patterns added after the initial release, including throat-clearing openers, faux-insight setups, colon reveals, importance puffery, vague attribution and synonym cycling, were informed by [no-ai-slop](https://github.com/petergyang/no-ai-slop) by Peter Yang (MIT License). A few example phrases come from that project; see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

Copyright © 2026 Darren Austin. The written material in this repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including commercially, with appropriate credit, a link to the license, and an indication of changes. Attribution must not imply endorsement.

Preferred attribution:

> **Human Writing Style Guide for Agents** by Darren Austin.  
> Source: https://github.com/Darren-Austin/human-writing-style-guide-for-agents  
> Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

If you modify or adapt the guide, indicate that changes were made. Where practical, link to the original repository so readers can find the source and future updates.
