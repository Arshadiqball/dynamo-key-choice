# dynamo-key-choice

People choosing a partition key from the table design.

The key is one of the design keys.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dynamo-key-choice
```

Manual:

```bash
cp -r skills/dynamo-key-choice ~/.claude/skills/dynamo-key-choice
```

## Command

```bash
python skills/dynamo-key-choice/scripts/check.py check skills/dynamo-key-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
