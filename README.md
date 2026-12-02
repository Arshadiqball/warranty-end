# warranty-end

People checking whether a gadget is still covered.

The end date is the purchase date plus the stated months. No rounding up.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/warranty-end
```

Manual:

```bash
cp -r skills/warranty-end ~/.claude/skills/warranty-end
```

## Command

```bash
python skills/warranty-end/scripts/check.py check skills/warranty-end/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
