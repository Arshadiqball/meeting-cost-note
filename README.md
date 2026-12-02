# meeting-cost-note

People deciding if a meeting is worth the hour.

The decision is written. The attendee count equals the roster length. A meeting with no decision is rejected.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/meeting-cost-note
```

Manual:

```bash
cp -r skills/meeting-cost-note ~/.claude/skills/meeting-cost-note
```

## Command

```bash
python skills/meeting-cost-note/scripts/check.py check skills/meeting-cost-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
