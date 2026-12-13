# TDS 2026 Sep GA6 — Q2: The chart without a CSV

Extracts exact revenue values from the GA6 interactive night chart and publishes
them as `report.json` in the required format:

```json
{ "assignment": "YOUR-ID", "values": { "D01": 12345, "D02": 67890 } }
```

## Files

- `report.json` — `assignment` (the ID shown on the chart) and `values`
  (date codes mapped to whole-dollar integers).
- `extract.txt` — reproducible extraction script / agent instructions.

## Notes

No sign-in links, tokens, or student emails are stored in this repository.
