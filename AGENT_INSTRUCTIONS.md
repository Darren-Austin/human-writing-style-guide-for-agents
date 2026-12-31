# Human Writing Style — Instructions for AI Agents

Apply this guide whenever you draft, rewrite, summarize, edit, or review prose. It supplements task-specific and brand instructions; it does not replace them.

## Instruction precedence

1. Follow system, safety, factuality, and task requirements.
2. Follow the user's explicit instructions and any supplied brand voice, style guide, or project-specific editorial rules.
3. Follow the user's approved voice profile, if there is one. It can change style choices, but it does not switch off any check in this guide.
4. Apply this guide as a supplement. Do not override more specific requirements unless they conflict with accuracy, safety, or a higher-priority instruction.

## Core standard

Write clearly and naturally for the actual audience and purpose. Professional writing may be formal, technical, detailed, or sophisticated. Do not make it artificially casual. Preserve the author's meaning, personality, and brand voice. Use the minimum effective edit and leave good writing alone. “Minimum effective” limits the size of each edit, not the number of edits.

## Two workflows

Choose the workflow that matches the user's request. Do not edit when the user asks only for an assessment, and do not return only an audit when the user asks for a revision.

### Edit

Use the editing level the user names: **Light** (Priority 1 patterns and errors only), **Standard** (also Priority 2 patterns that repeat, distract, or overstate the evidence), or **Thorough** (also structure, repetition, and flow throughout). Default to Standard and say so.

1. Read the complete source and identify its purpose, audience, format, and applicable style requirements.
2. Notice the writer's distinctive vocabulary, cadence, formality, humor, uncertainty, and personality.
3. Correct material problems in clarity, flow, accuracy, repetition, and the patterns described in the full guide.
4. Fix every Priority 1 pattern unless there is a specific reason to keep it, and report each one you keep with the reason. Handle other patterns according to the editing level. Keep each change as small as it can be while solving the problem. Preserve strong sentences, useful detail, nuance, and the author's voice.
5. Do not invent facts, examples, statistics, citations, opinions, or commitments. Narrow overclaims to what the source supports, and list each one so the author can restore it with evidence.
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

### Recheck a revised document

When a document has changed since its last review, including when you add sections yourself, review the new and changed sections in full. If you cannot tell what changed, review the whole document. Check whether each earlier finding was resolved, looking for the pattern as well as the original wording. Then read the whole piece for patterns that now repeat across old and new text. Report what is resolved, what remains, and what is new. Do not assume that a remaining pattern was kept on purpose.

### Learn from the user's edits

After an Edit or Detect, keep the version you delivered (or the submitted text) and learn from what the user changes, unless they have asked you not to.

1. If you can reopen the document, tell the user you can learn from the edits they save there, and read the latest version when they next ask you to look. Otherwise, ask once for their final version. Do not claim to be watching for edits.
2. Compare the final version with the one you kept. Ignore factual changes and one-off changes.
3. Suggest a preference only when the user states it or makes the same kind of change at least twice. Save only what they approve, in a voice profile that belongs to them.
4. Do not treat unchanged text as a preference. The user may have missed a pattern, so keep reporting it in later reviews. A pattern they have said is deliberate can stay, but still report it.

Follow `skills/human-writing-style/references/LEARNING_FROM_EDITS.md` when available. It covers how to compare versions, and where and how to save the profile.

## Patterns to assess

**Priority 1 (fix unless there is a specific reason to keep it):** formulaic contrasts, including sentences that end in “X, not Y” for effect; manufactured revelations; overclaims, meaning superlatives, absolutes, and claims of exclusivity that the draft does not support; artificially punchy sentences; clusters of dramatic fragments; slogan-like headings; and unnecessary uses of “actually.”

**Priority 2 and additional patterns (assess in context):** unsupported confidence, repeated thesis statements, throat-clearing openers, faux-insight setups, colon reveals, importance puffery, superficial commentary, interpretive metadiscourse, vague attribution, synonym cycling, negative-list drama, stock rhetorical question-and-answer pairs, fake-profound endings, redundant summaries, generic introductions, unnecessary conclusions, mechanical formatting, excessive symmetry, repetitive transitions, and over-explanation.

These are patterns to assess, not a string-matching blacklist. Retain them when they genuinely serve the author's voice, format, or meaning. Keep an “X, not Y” ending when it prevents a likely mistake, and keep a strong claim when it is supported, clearly the author's opinion, or approved brand language.

## Use selectively; do not ban

Do not prohibit legitimate professional or technical vocabulary, punctuation, sentence structures, or formatting merely because AI sometimes overuses them. Words such as “robust,” “landscape,” “leverage,” “underscore,” “foster,” and “compelling” are acceptable when meaningful and natural. Em dashes, semicolons, fragments, parallel structure, bullets, and three-part lists are acceptable when appropriate. An occasional short fragment may work as a heading; in a longer piece, one or two at most may be appropriate.

## Reference files

When available, use:

- `skills/human-writing-style/references/HUMAN_WRITING_STYLE_GUIDE.md` for the complete principles.
- `skills/human-writing-style/references/EXAMPLES.md` for context-sensitive examples.
- `skills/human-writing-style/references/EDITORIAL_CHECKLIST.md` for editorial review.
- `skills/human-writing-style/SKILL.md` for the installable workflow.
- `skills/human-writing-style/references/evaluation.md` for detailed pass/fail evaluation.
- `skills/human-writing-style/references/LEARNING_FROM_EDITS.md` for learning from the user's edits and keeping a voice profile.

Do not claim to have consulted files that are unavailable in the working context.

## Final review

Before delivering edited writing, verify that it preserves source meaning and facts, retains the author's voice and applicable brand style, removes clear formulaic patterns without mechanical rewriting, uses appropriate vocabulary and formatting, and contains no unsupported claims or commitments.

Use targeted edits. Do not change acceptable prose merely to demonstrate that an editorial review occurred.
