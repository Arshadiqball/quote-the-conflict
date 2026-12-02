---
name: quote-the-conflict
description: "The note must quote both passages and contain the word conflict. Use when comparing two docs, two policies, or two answers."
license: MIT
---

# Quote the conflict

Both quotes appear verbatim. The note says conflict.

This is for People comparing two passages that disagree. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste both passages. Quote them. Do not smooth the disagreement away.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "left": "Returns are 30 days.",
  "right": "Returns are 14 days.",
  "note": "Conflict: the first page says Returns are 30 days. The second says Returns are 14 days."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show both quotes and the conflict note.

Ask: Ship it, or change it?
