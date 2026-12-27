# Human Writing Style Guide for Agents

A practical, brand-neutral set of writing principles for people and AI systems that want clear, natural, credible prose.

This resource is designed to **supplement an existing brand voice, editorial policy, or style guide**. It does not prescribe one universal personality, level of formality, vocabulary, or house style. A financial institution, technical team, nonprofit, public agency, and consumer brand should be able to use it alongside their own guidance.

## The guiding principle

> Write to communicate, not to impress. Use natural language, express ideas directly, and let the substance of the writing speak for itself. Avoid unnecessary rhetorical flourishes, artificial emphasis, and predictable writing formulas. Good writing does not need to call attention to itself.

Natural writing can be formal, technical, precise, warm, concise, detailed, or conversational. The right choices depend on the audience, purpose, author, and organization. The goal is not to make every writer sound alike. It is to remove habits that make writing feel formulaic, inflated, or less credible.

## Files in this repository

- [`HUMAN_WRITING_STYLE_GUIDE.md`](HUMAN_WRITING_STYLE_GUIDE.md) — the complete principles and practical guidance.
- [`AGENT_INSTRUCTIONS.md`](AGENT_INSTRUCTIONS.md) — concise instructions for AI writing agents.
- [`EDITORIAL_CHECKLIST.md`](EDITORIAL_CHECKLIST.md) — the required final review process.
- [`EXAMPLES.md`](EXAMPLES.md) — examples of common patterns and more natural alternatives.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — how to suggest improvements.
- [`LICENSE`](LICENSE) — Creative Commons Attribution 4.0 International for the written material.

## How to use it

This guide is designed to supplement existing brand voice, editorial, and AI agent instructions. It can be adopted in several ways, depending on the tools and workflows you use.

### For people

Read `HUMAN_WRITING_STYLE_GUIDE.md` to understand the principles and recommendations. Use `EXAMPLES.md` to see how they apply in practice and `EDITORIAL_CHECKLIST.md` when reviewing important or externally published writing.

Adapt the guidance to your audience, organization, and existing editorial standards. The goal is to improve writing quality without making every author sound alike.

### For AI agents

The repository includes dedicated instructions and reference material for AI writing agents. Choose the integration method that best fits your environment.

**Option 1: Add the guide to a project repository**

For coding agents and other tools that recognize `AGENTS.md`:

1. Copy `AGENTS.md` into the root of your project repository.
2. Copy `AGENT_INSTRUCTIONS.md`, `HUMAN_WRITING_STYLE_GUIDE.md`, `EDITORIAL_CHECKLIST.md`, and `EXAMPLES.md` into the project.
3. Keep the files together so the agent can follow the instructions and consult the supporting guidance.

The included `AGENTS.md` provides an entry point that directs agents to the relevant files. Agent support for `AGENTS.md` varies by tool, so check the documentation for your particular environment.

**Option 2: Add the instructions to an AI agent's configuration**

For AI tools that support persistent project instructions or custom instructions:

1. Copy the contents of `AGENT_INSTRUCTIONS.md` into the appropriate instruction field.
2. Upload or otherwise make `HUMAN_WRITING_STYLE_GUIDE.md`, `EDITORIAL_CHECKLIST.md`, and `EXAMPLES.md` available as reference material.
3. Instruct the agent to consult the full guide when drafting or editing content and use the checklist as a final editorial review.

**Option 3: Reference the guide from existing instructions**

If your AI agent already has project-specific instructions, you can add a short directive referencing this guide rather than replacing or duplicating your existing instructions.

For example:

> Apply the Human Writing Style Guide for Agents as a supplement to the existing brand voice and project instructions. Follow `AGENT_INSTRUCTIONS.md`, consult `HUMAN_WRITING_STYLE_GUIDE.md` and `EXAMPLES.md` as needed, and use `EDITORIAL_CHECKLIST.md` for a final review. Preserve the established brand voice and do not mechanically rewrite acceptable prose.

### Working with an existing brand voice

This guide does not replace your organization's brand voice or editorial standards. Provide both sets of instructions to your AI agent.

Your brand guide defines how your organization communicates. The Human Writing Style Guide for Agents provides additional guidance for avoiding formulaic, artificial, or unnecessarily theatrical writing habits.

When instructions conflict, follow the precedence rules in `AGENT_INSTRUCTIONS.md`.

### For contributors

Have an idea for improving the guide? Use the **Suggest an Improvement** issue form in the GitHub repository. Specific examples and proposed wording are particularly helpful.

## Priority model

The guide distinguishes between:

1. **Avoid** — patterns that reliably make writing sound artificial, theatrical, or condescending. Remove them unless there is a clear, specific reason to retain one.
2. **Use selectively** — legitimate techniques that become distracting through repetition or unnecessary use. A short fragment may occasionally work as a heading; in a longer piece, one or two at most may be appropriate.
3. **Follow context and house style** — choices that should be determined by the author, audience, subject, brand, and publication format. This includes professional vocabulary such as “robust,” “landscape,” “leverage,” “underscore,” “foster,” and “compelling,” which should be judged by usefulness and frequency rather than treated as prohibited words.

This distinction matters. A technique is not inherently bad because AI systems sometimes overuse it. The issue is whether it serves the writing.

## Editorial use

The checklist is intended as a final quality-control pass, not a mechanical rewriting algorithm. Review the whole piece, fix the most consequential issues, and preserve the author's meaning and voice. Do not rewrite sound prose simply to make it different.

## Status and contributions

This is a practical, evolving resource. Suggestions that improve clarity, portability, and usefulness across different industries are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Attribution

This guide is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including for commercial purposes, as long as you provide appropriate credit, link to the license, and indicate whether you made changes. Your attribution must not suggest that the original author endorses you or your use.

When sharing or adapting this guide, the preferred attribution is:

> **Human Writing Style Guide for Agents** by Darren Austin.
> Source: https://github.com/Darren-Austin/human-writing-style-guide-for-agents
> Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

If you modify or adapt the guide, please indicate that changes have been made. Where practical, link directly to the original GitHub repository so readers can find the source material and any future updates. Attribution does not imply endorsement by the original author.
