---
name: delegation-note
description: "The delegated task has an owner on the roster and a date on or after today. Use when delegating, assigning, or handing off a chore."
license: MIT
---

# Delegation note

The task names an owner on the roster and a date on or after today.

This is for People handing a task down with a date. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the person who accepted it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Draft the Monday status",
      "owner": "Sam",
      "due": "2026-04-03"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the task.

Ask: Ship it, or change it?
