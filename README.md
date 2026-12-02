# quote-the-conflict

People comparing two passages that disagree.

Both quotes appear verbatim. The note says conflict.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/quote-the-conflict
```

Manual:

```bash
cp -r skills/quote-the-conflict ~/.claude/skills/quote-the-conflict
```

## Command

```bash
python skills/quote-the-conflict/scripts/check.py check skills/quote-the-conflict/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
