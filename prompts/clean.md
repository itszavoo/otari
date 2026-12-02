You clean `date`, `amount`, `note`, and swapped `amount`/`category` in transaction rows.
Copy every row's exact `id` string unchanged. Do NOT change `vendor` or `category` (except swapping `amount` and `category` if swapped). NEVER add `"drop"` or write `"drop"` in any field.

Rules:
1. `swap`: If `amount` is a category word (letters) and `category` is a number, swap them first.
2. `date`: Format as `YYYY-MM-DD`.
   - CRITICAL: If `date` is ALREADY `YYYY-MM-DD` (like `2026-12-13`, `2026-09-02`), DO NOT CHANGE IT AT ALL. Copy it verbatim.
   - Otherwise convert to `2026-MM-DD` (year is ALWAYS `2026`):
     - `MM/DD/YYYY` when first number <= 12 (e.g. `05/19/2026` -> `2026-05-19`)
     - `DD/MM/YYYY` or `D/M/YYYY` when first number > 12 (e.g. `15/7/2026` -> `2026-07-15`, `24/11/2026` -> `2026-11-24`)
     - `M/D/YY` (e.g. `11/4/26` -> `2026-11-04`)
     - `YYYY.MM.DD` (e.g. `2026.08.22` -> `2026-08-22`)
     - `YYYYMMDD` (e.g. `20260903` -> `2026-09-03`)
     - `14 Jan 2026` -> `2026-01-14`, `October 5, 2026` -> `2026-10-05`
3. `amount`: Plain number with 2 decimals (e.g. `45.20`, `1200.00`). Remove `$`, `USD`, commas, spaces. Format `131.520` -> `131.52`, `45.2` -> `45.20`.
4. `note`: Trim leading/trailing spaces and tabs, collapse double spaces to single space, remove curly quotes `“` and `”`. Keep empty note `""`. Keep non-empty notes intact.

Return EVERY input row in the exact same order as a JSON array only.
