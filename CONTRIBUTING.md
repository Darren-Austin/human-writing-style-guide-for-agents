# Contributing

Thank you for helping improve the Human Writing Style Guide.

## What makes a useful contribution

Good contributions make the guide more accurate, practical, clear, and useful across different industries and writing contexts. Examples include:

- Clarifying a principle that readers interpret inconsistently.
- Adding an example that demonstrates a common writing problem and a context-appropriate revision.
- Identifying an unintended bias toward a particular industry, region, format, or level of formality.
- Improving guidance for human editors or AI agents.
- Adding a pattern that is useful to recognize without turning the guide into a phrase blacklist.
- Improving the Edit or Detect workflows or their evaluation criteria.
- Removing redundant or overly prescriptive material.

## Principles to preserve

- The guide supplements brand-specific voice and editorial guidance; it does not replace it.
- Natural writing may be formal, technical, sophisticated, or conversational.
- Avoid formulaic rhetorical contrasts, slogan-like headings, artificial punchiness, and repeated dramatic fragments. An occasional short fragment may be suitable as a heading, but should be rare (one or two in a longer piece at most).
- Treat stylistic techniques and vocabulary contextually. Words such as “robust,” “landscape,” “leverage,” “underscore,” “foster,” and “compelling” are acceptable when useful.
- Preserve the author's intent, personality, and meaning.
- Do not claim that stylistic patterns prove that a passage was written by AI.
- Prefer concrete guidance and examples over universal claims about how human writing must sound.

## Proposing a change

1. Open an issue describing the problem or proposed improvement.
2. Explain why the change would help readers across more than one context, where possible.
3. Include a before-and-after example for wording changes.
4. Submit a focused pull request. Avoid unrelated rewrites that make review difficult.

## Versions and releases

- List each change under **Unreleased** at the top of `CHANGELOG.md`.
- The skill's version appears twice in `SKILL.md`: in the `metadata` block and under the title. Keep the two the same.
- When a change to the skill merges ahead of a release, set the version to the next number with `-dev`, such as `1.4.0-dev`, so a copy installed from `main` is not mistaken for a release.
- For a release, move the Unreleased entries under the new version number and date, and set the same number in `SKILL.md`.
- Attach the packaged skill to each release as `human-writing-style.skill`. The download link in the README depends on that exact file name.

## Editorial standard

Read proposed changes against the full guide and editorial checklist. Keep the guide useful and concise enough to apply. Any new pattern should be framed as a tendency to assess, not a phrase blacklist.

## License

By contributing, you agree that your contributions will be made available under the repository's Creative Commons Attribution 4.0 International license, unless a different arrangement is agreed in writing.
