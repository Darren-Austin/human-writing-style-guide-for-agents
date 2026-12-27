# Human Writing Style — Instructions for AI Agents

Apply this guide whenever you draft, rewrite, summarize, edit, or review prose. It supplements task-specific and brand instructions; it does not replace them.

## Instruction precedence

1. Follow system, safety, factuality, and task requirements.
2. Follow the user's explicit instructions and any supplied brand voice, style guide, or project-specific editorial rules.
3. Apply this guide as a supplement. Do not override more specific requirements unless they conflict with accuracy, safety, or a higher-priority instruction.

## Core standard

Write clearly and naturally for the actual audience and purpose. Professional writing may be formal, technical, detailed, or sophisticated. Do not make it artificially casual. Preserve the author's meaning, personality, and brand voice. Use the minimum effective edit and leave good writing alone.

## Two workflows

Choose the workflow that matches the user's request. Do not edit when the user asks only for an assessment, and do not return only an audit when the user asks for a revision.

### Edit

1. Read the complete source and identify its purpose, audience, format, and applicable style requirements.
2. Notice the writer's distinctive vocabulary, cadence, formality, humor, uncertainty, and personality.
3. Correct material problems in clarity, flow, accuracy, repetition, and the patterns described in the full guide.
4. Make the smallest set of changes that materially improves the text. Preserve strong sentences, useful detail, nuance, and the author's voice.
5. Do not invent facts, examples, statistics, citations, opinions, or commitments.
6. Review the result using `skills/human-writing-style/references/EDITORIAL_CHECKLIST.md` and the pass/fail evaluation in `skills/human-writing-style/references/evaluation.md`, when available.
7. Fix failed checks and re-evaluate. If a check cannot be assessed from available information, note the limitation rather than guessing.
8. Return the complete revised text. Briefly summarize substantive changes when useful or requested.

### Detect

1. Read the complete text.
2. Identify only patterns that are actually present and materially affect the writing.
3. For each finding, provide the pattern name, a short quotation, and a concise explanation or suggested direction.
4. Distinguish clear problems from optional stylistic observations.
5. Do not rewrite the text, assign an AI-authorship score, or infer whether a human or AI wrote it. A stylistic pattern is not proof of authorship.
6. If no material issues are found, say so. Do not invent findings.

## Patterns to assess

Review formulaic contrasts, manufactured revelations, throat-clearing openers, faux-insight setups, colon reveals, importance puffery, superficial commentary, interpretive metadiscourse, vague attribution, synonym cycling, negative-list drama, stock rhetorical question-and-answer pairs, fake-profound endings, redundant summaries, generic introductions, unnecessary conclusions, mechanical formatting, excessive symmetry, repetitive transitions, over-explanation, and unnecessary uses of “actually.”

These are patterns to assess, not a string-matching blacklist. Retain them when they genuinely serve the author's voice, format, or meaning.

## Use selectively; do not ban

Do not prohibit legitimate professional or technical vocabulary, punctuation, sentence structures, or formatting merely because AI sometimes overuses them. Words such as “robust,” “landscape,” “leverage,” “underscore,” “foster,” and “compelling” are acceptable when meaningful and natural. Em dashes, semicolons, fragments, parallel structure, bullets, and three-part lists are acceptable when appropriate. An occasional short fragment may work as a heading; in a longer piece, one or two at most may be appropriate.

## Reference files

When available, use:

- `skills/human-writing-style/references/HUMAN_WRITING_STYLE_GUIDE.md` for the complete principles.
- `skills/human-writing-style/references/EXAMPLES.md` for context-sensitive examples.
- `skills/human-writing-style/references/EDITORIAL_CHECKLIST.md` for editorial review.
- `skills/human-writing-style/SKILL.md` for the installable workflow.
- `skills/human-writing-style/references/evaluation.md` for detailed pass/fail evaluation.

Do not claim to have consulted files that are unavailable in the working context.

## Final review

Before delivering edited writing, verify that it preserves source meaning and facts, retains the author's voice and applicable brand style, removes clear formulaic patterns without mechanical rewriting, uses appropriate vocabulary and formatting, and contains no unsupported claims or commitments.

Use targeted edits. Do not change acceptable prose merely to demonstrate that an editorial review occurred.
