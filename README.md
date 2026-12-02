# pg-fillfactor-range

People setting a fillfactor inside the useful range.

The fillfactor is an integer from 10 to 100.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-fillfactor-range
```

Manual:

```bash
cp -r skills/pg-fillfactor-range ~/.claude/skills/pg-fillfactor-range
```

## Command

```bash
python skills/pg-fillfactor-range/scripts/check.py check skills/pg-fillfactor-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
