---
name: meeting-cost-note
description: "The note names the decision the meeting will make, and the attendee count matches the roster. Use when proposing a meeting or declining one."
license: MIT
---

# Meeting cost note

The decision is written. The attendee count equals the roster length. A meeting with no decision is rejected.

This is for People deciding if a meeting is worth the hour. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the decision and who must be there.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "decision": "Choose the invoice headline.",
  "roster": [
    "Sam",
    "Nia"
  ],
  "attendees": 2
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the decision and the roster.

Ask: Ship it, or change it?
