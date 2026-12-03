# delegation-note

People handing a task down with a date.

The task names an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/delegation-note
```

Manual:

```bash
cp -r skills/delegation-note ~/.claude/skills/delegation-note
```

## Command

```bash
python skills/delegation-note/scripts/check.py check skills/delegation-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
