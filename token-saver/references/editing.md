# Showing changes instead of rewrites

Why: rewriting a 200-line file to change 3 lines spends ~2,000 output tokens, and the rewrite is re-read on every later turn. Showing just the change costs a few dozen tokens and is easier to review.

## Code
- Show the changed function or block, or a minimal before → after, and say where it goes: `# utils.py, inside parse_dates():`.
- A one-line fix can be one line: "In `utils.py` (`parse_dates()`), change `'%d/%m/%Y'` to `'%Y-%m-%d'`."
- Several separate edits: number them, each with its anchor.
- Use a unified diff only if the user likes diffs or the edits are scattered; otherwise a replacement block is easier to paste.
- Code you give must be complete for its part. Never leave `...` placeholders the user has to fill inside new code. A marker like `# ... rest of the function unchanged` is fine only for code that really is unchanged.
- Give the whole file if most of it changes, if it's under ~30 lines, or if the user asks.
- New code that didn't exist before isn't a "change": write it in full.

## Documents and writing
- Quote the original and give the replacement, in document order:
  `Pricing: "Starter plan, $9/month (billed yearly)" → "Starter plan, $12/month (billed yearly)"`
- Include knock-on edits (totals, dates, cross-references, summary lines) so nothing is left inconsistent. If you checked and nothing else depends on the change, say so in a few words.
- Give the full document if the user asks, if the change is pervasive (tone rewrite, restructure, translation), or if it's short and the user will paste it somewhere whole.

## Files and artifacts
- If the content lives in a file or artifact you can edit (artifact update, str_replace or edit tools), patch it in place and reply with one line on what changed. Don't regenerate the whole thing.
- When you create a file, don't also paste its full content into the chat; a one-line description is enough.
