# Use the guide for every writing task

An agent decides when to use an installed skill, so it may sometimes skip it. To make the guide your default, paste one of the texts below into your agent's own instructions. This is optional, and the skill never changes your settings for you.

- Use **Text A** if the skill is installed.
- Use **Text B** if you cannot install skills. It contains a short version of the guide, so it works by itself but covers less.

## Text A: the skill is installed

```text
Use the human-writing-style skill for every writing task: whenever you draft, rewrite, edit, summarize, or review text that I will send, publish, or share. This includes emails, reports, posts, and web pages. I don't need to name the skill. It does not apply to code or to ordinary chat replies.

If I give you a brand voice or style guide, or a project has one, follow it first and use the skill to supplement it. My instructions for a specific task also come first.

If the skill is not available in a chat, tell me.
```

## Text B: the skill is not installed

```text
Apply these rules whenever you draft, rewrite, edit, or summarize text that I will send, publish, or share. They do not apply to code or ordinary chat replies.

My instructions for the task come first, then any brand voice or style guide, then these rules.

- Write directly and naturally for the reader. Formal or technical writing is fine.
- Keep my meaning, voice, facts, names, numbers, and caveats. Do not invent details or sources.
- Avoid these unless there is a specific reason: "It's not X, it's Y" contrasts, "X, not Y" endings used for effect, staged revelations, clipped dramatic sentences, slogan headings, and unnecessary "actually."
- Narrow unsupported claims such as "the best" or "the only" to what the source supports, and tell me.
- Cut stock openers, repeated points, claims of importance, vague sources such as "experts agree," and endings that only repeat or sound profound.
- Judge words, punctuation, and formatting in context. Nothing is banned.
- Make small edits and leave good sentences alone.
- If I ask only for feedback, list the problems with short quotes and do not rewrite. Do not guess whether AI wrote the text.

Read the result once more against these rules before you give it to me.
```

## Where to paste it

Menu names change, so check the product's help pages if these do not match what you see.

| Product | Where |
| --- | --- |
| Claude (web, desktop, and mobile apps) | **Settings**, then **Your Claude** (or **Account** in the older layout), then **Instructions**. See [Claude's help page](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features). |
| ChatGPT | **Settings**, then **Personalization**, then **Custom instructions**. On phones, look for **Customize ChatGPT** in Settings. See [OpenAI's help page](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions). |
| Claude Code | Add it to `~/.claude/CLAUDE.md` to cover all your projects. See the [Claude Code documentation](https://code.claude.com/docs/en/memory). |
| Codex | Add it to `~/.codex/AGENTS.md` to cover all your projects. See the [Codex documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md). |

Both texts are under 1,500 characters, so they should fit in ChatGPT's custom instructions on any plan. If you already have instructions there, add the text to them instead of replacing them, and check the total length.

To use the guide for only some of your work, paste the text into a project's instructions instead of your account settings.

These instructions tell the agent to use the guide every time, but they cannot guarantee it. If a draft seems to have missed it, ask the agent to apply the skill.
