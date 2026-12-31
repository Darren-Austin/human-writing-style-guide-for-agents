# Changelog

## Unreleased

No changes yet.

## v1.4.1 – 2026-12-31

- Added Claude app install steps to the README, with a direct link to the latest skill file.
- Added README steps for getting notified of releases, checking your version, and updating the skill.
- Added a privacy statement covering the skill, the voice profile, and the separate `npx skills` tool.
- Added a contribution guide step to attach the skill file to each release, because the download link depends on it.
- The skill's writing guidance has not changed since v1.4.0.

## v1.4.0 – 2026-12-31

- Added a way for agents to learn from the edits a user makes after a review. The agent reads the saved version when it can open the document, and asks for the final version when it cannot.
- Added a personal voice profile. The user approves each preference before it is saved, and the profile is kept outside the skill and this repository.
- Made clear that a pattern the user left in is not a preference. The profile does not stop the skill from flagging it.
- Added a voice profile check to the editorial checklist and evaluation.
- Added optional text to paste into Claude, ChatGPT, Claude Code, or Codex instructions so the guide applies to every writing task, with a version for people who cannot install skills.
- Broadened the skill's description to cover writing tasks that do not mention style.

## v1.3.0 – 2026-12-31

- Moved overclaims (unsupported superlatives, absolutes, and claims of exclusivity) from Priority 2 to Priority 1, so every editing level now fixes them. Agents narrow each one to what the source supports and tell the author.
- Added guidance and examples for sentences that end in “X, not Y,” including when to keep them.
- Added a recheck step for documents that change after a review.
- Added a version number to the skill, and instructions for checking which version is installed.
- Added an Unreleased section to this changelog and release steps to the contribution guide.
- Renumbered sections 3.6 to 3.18 of the full guide as 3.7 to 3.19 to make room for the new overclaims section.
- Improved the clarity of the README introduction.

## v1.2.0 – 2026-12-27

- Added Light, Standard, and Thorough editing levels, with Standard as the default.
- Made Priority 1 patterns fix-by-default in the skill and agent instructions. Agents now report any they keep, with the reason.
- Added artificially punchy sentences and unsupported confidence to the skill's pattern list.
- Clarified that “minimum effective” limits the size of each edit, not the number of edits.
- Added a short note to the README on why the guide was created.

## v1.1.0 – 2026-12-27

- Replaced the license summary with the full CC BY 4.0 legal text.
- Credited Peter Yang's no-ai-slop and added its MIT license notice.
- Moved the full guide, examples, and checklist into the skill's `references/` folder so they install with the skill.
- Expanded the guide with additional AI-associated writing patterns, including throat-clearing, faux-insight setups, colon reveals, importance puffery, vague attribution, synonym cycling, and artificial endings.
- Added separate Edit and Detect workflows for AI agents.
- Strengthened the editorial checklist with pass/fail criteria for meaning, factual integrity, voice preservation, minimum effective editing, and avoiding overcorrection.
- Added an Agent Skills-compatible package with installation instructions and a detailed evaluation reference.

## v1.0.0 – Initial public release

- Published the Human Writing Style Guide.
- Added AI agent instructions.
- Added an editorial checklist.
- Added practical before-and-after examples.
- Added contribution guidelines and GitHub issue form.
