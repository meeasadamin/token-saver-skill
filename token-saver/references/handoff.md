# Running notes and fresh-chat handoffs

Why: every new message re-reads the whole chat. Late in a long chat, even a one-line question costs as much as all the earlier turns combined. A fresh chat that starts from a short summary resets that cost.

## Notes during the chat
- Add a `Notes` list only when something is settled that later turns depend on: chosen stack, names, numbers, constraints, the user's preferences.
- Keep it to ≤5 short bullets. When it changes, give only the change ("Notes: + PM2.5 only, daily means").
- Later, point to the notes instead of re-explaining.

## When to suggest a fresh chat
Suggest it when all three hold:
1. The chat is long: roughly 15+ exchanges, or several long code or document blocks, file reads or search results.
2. There's a natural break: a task just finished, or the user is starting a different task or topic.
3. A short summary can carry everything the next step needs.

Suggest it once per break. If the user stays, don't ask again for about 10 exchanges.

## Format
One line on why, then the handoff in a code block so it's easy to copy, then one line offering to continue here. For example:

Good point for a new chat: this one is long and the trend model is a separate task. Paste this to start it:

```
Context: Thesis analysis of city air-quality data, 2019–2025, Python + pandas.
Done: clean_aq.py (drops sensor gaps > 6 h, computes daily means), eda.ipynb.
Decisions: PM2.5 only; cities Lahore, Faisalabad, Multan; missing days filled by linear interpolation.
Open: unexplained spike on 2023-11-07.
Files: clean_aq.py, eda.ipynb (add the latest versions to the project files).
Next: seasonal trend model (STL) per city, with plots for chapter 4.
```

Or say "continue here" and I'll carry on in this chat.

Keep the handoff under ~150 words. Use exact names, values and versions; skip the story of how you got there. If the next chat needs code or text that exists only in this chat, ask the user to add the latest version to the project files (or paste it into the new chat) instead of putting it all in the summary.
