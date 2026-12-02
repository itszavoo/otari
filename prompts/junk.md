Every row you receive has an empty `id` and is a junk row (repeated header, TOTAL row, dashes, or blank row).
Return a JSON array with `"drop": true` for EVERY row, keeping the empty `"id": ""`.
Example output: `[{"id": "", "drop": true}]`
JSON array only.
