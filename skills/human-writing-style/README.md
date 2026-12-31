# Human Writing Style Skill

An Agent Skills-compatible package for applying the Human Writing Style Guide in AI agents that support the Agent Skills format.

## Install

Using the Skills CLI:

```bash
npx skills add Darren-Austin/human-writing-style-guide-for-agents --skill human-writing-style --global
```

For the Claude app, download [`human-writing-style.skill`](https://github.com/Darren-Austin/human-writing-style-guide-for-agents/releases/latest/download/human-writing-style.skill) and follow the [install steps](https://github.com/Darren-Austin/human-writing-style-guide-for-agents#option-1-install-the-skill). The main README also covers [updates](https://github.com/Darren-Austin/human-writing-style-guide-for-agents#get-updates) and [privacy](https://github.com/Darren-Austin/human-writing-style-guide-for-agents#privacy).

You can also ask a supported coding agent to install the skill from:

`https://github.com/Darren-Austin/human-writing-style-guide-for-agents/tree/main/skills/human-writing-style`

To have it used for every writing task, paste the text in [`ALWAYS_ON_INSTRUCTIONS.md`](https://github.com/Darren-Austin/human-writing-style-guide-for-agents/blob/main/ALWAYS_ON_INSTRUCTIONS.md) into your agent's instructions.

## Workflows

- **Edit:** Make the minimum effective changes, preserve the author's voice and supported meaning, then complete the pass/fail evaluation.
- **Detect:** Identify specific patterns with short quotations and explanations. Do not rewrite the text or claim that patterns prove AI authorship.

After either workflow, the agent offers to learn from your final version. It saves only the preferences you approve, in a voice profile that stays with you. Patterns you leave in are still flagged in later reviews. See `references/LEARNING_FROM_EDITS.md`.

The skill instructions are in `SKILL.md`. The detailed evaluation is in `references/evaluation.md`.

The skill supplements brand and project instructions; it does not replace them. The main guide, examples, and editorial checklist are in `references/` and install with the skill.
