# ghost-codes

Access codes for the Ghost scanner activation gate.

Add a code by committing a new entry to `codes.json` under `"codes"`:

```json
"1234": {"note": "who it was given to", "used": false}
```

The scanner pulls this file on each run (falls back to built-in codes if offline).
