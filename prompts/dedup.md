Scan the input rows and find any `id` that appears MORE THAN ONCE.
Output ONLY a JSON array containing one object `{"id": "<duplicate_id>", "drop": true}` for each duplicated `id`.

Rules:
- Do NOT echo all input rows. Do NOT output unique `id`s. Do NOT output date, vendor, amount, category, or note.
- Output `[]` ONLY if you verify there are zero duplicate `id`s in the input.
JSON array only.
