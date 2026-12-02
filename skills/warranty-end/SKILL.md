---
name: warranty-end
description: "The stated end date must equal the purchase date plus the warranty months. Use when checking a warranty, a coverage end, or a registration card."
license: MIT
---

# Warranty end date

The end date is the purchase date plus the stated months. No rounding up.

This is for People checking whether a gadget is still covered. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the purchase date and the months of coverage.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "purchase": "2026-01-15",
  "months": 12,
  "ends": "2027-01-15"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the end date the gate computed against yours.

Ask: Ship it, or change it?
