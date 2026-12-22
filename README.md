# Token Saver: a Claude skill for leaner Project chats

**Author:** Asad Amin ([@meeasadamin](https://github.com/meeasadamin)) · **License:** MIT

Token Saver makes Claude use fewer tokens in Claude Project chats without cutting substance, so your usage limit lasts longer.

## What it does

- Cuts filler: no greetings, restated requests, recaps or "let me know" lines.
- Shows small edits to code and documents as changes, not full rewrites.
- Reads only the files and lines a task needs, and searches without repeats.
- Asks one short question when a request is genuinely unclear, instead of writing a long answer on a guess.
- Suggests a new chat with a paste-ready handoff summary when a long chat moves to a new task.
- Switch it off anytime: say **full detail** for one full answer, **full detail on** to stay detailed, **full detail off** or **lean** to go back.

It never cuts accuracy, important warnings, steps, code or data.

## Test results

Tested with Anthropic's skill-creator workflow on 7 simulated Project tasks (bug fix, cover letter, research, proposal edit, data analysis, a 6-turn coding chat, an unclear request), Claude Opus 5.5, 3 runs with and 3 without the skill, graded blind.

| | Without skill | With skill |
|---|---|---|
| Tokens Claude wrote | 7,787 | 4,437 (**−43%**) |
| Total chat tokens, including the skill's own instructions | 21,682 | 20,565 (**−5%**) |
| Quality checks passed | 100% | 100% |
| Blind quality score (out of 10) | 8.8 | 8.4 |

Savings are largest in long chats and code fixes. For a single short task, the skill's ~600 tokens of instructions can cost slightly more than it saves.

## Install

**claude.ai (web, desktop, mobile)**

1. Turn on code execution: Settings > Capabilities > "Code execution and file creation".
2. Download [`token-saver.zip`](token-saver.zip) from this repo.
3. Click **Plugins** in the sidebar (or go to claude.ai/plugins) > **Add** > **Upload plugin**, and choose the ZIP. If your sidebar shows **Customize**, go to Customize > Skills > **+** > **+ Create skill** > **Upload a skill**.
4. Optional: add `Use the token-saver skill in every chat in this project.` to a Project's instructions so it always loads there.

**Claude Code**

Copy the `token-saver` folder into `~/.claude/skills/` (personal) or `.claude/skills/` in your project.

## Files

```
token-saver/
├── SKILL.md                      core rules (~600 tokens)
└── references/
    ├── editing.md                formats for showing changes
    ├── reading-and-search.md     narrow file reads and searches
    └── handoff.md                notes and new-chat handoffs
```

Built by Asad Amin with Claude, using Anthropic's skill-creator.
