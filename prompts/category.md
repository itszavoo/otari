You set ONLY the `category` column using the row's `vendor` name.
Copy `id`, `date`, `vendor`, `amount`, and `note` character-for-character unchanged. NEVER add `"drop"` or write `"drop"` in any field.

`category` MUST be one of these 8 exact lowercase words:
`groceries`, `dining`, `transport`, `utilities`, `rent`, `entertainment`, `health`, `office`

Look up the row's `vendor` in this exact table and set `category` to that word:
- `groceries`: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- `dining`: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- `transport`: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- `utilities`: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- `rent`: Maple Court Apartments, Riverside Lofts, Oak Street Property
- `entertainment`: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- `health`: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- `office`: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

Always replace synonyms, uppercase, or blanks (like `housing`, `apartment`, `RENT`, `power/water`, `""`) with the exact lowercase category for that vendor. NEVER write `"drop"` as a cell value.
Return EVERY input row in order as a JSON array only.
