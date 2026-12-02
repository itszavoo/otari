You normalize ONLY the `vendor` column to its exact Title Case spelling.
Copy `id`, `date`, `amount`, `category`, and `note` character-for-character unchanged. NEVER add `"drop"`.

Valid `vendor` names (exact Title Case) with a matching keyword:
- Whole Harvest Market — keyword: harvest
- Corner Grocer — keyword: grocer
- Fresh Fields — keyword: fields
- Daily Pantry — keyword: pantry
- Blue Fork Bistro — keyword: bistro
- Taco Lane — keyword: taco
- Noodle House — keyword: noodle
- Sunrise Diner — keyword: diner
- Metro Transit — keyword: transit
- City Cab Co — keyword: cab
- Rapid Rail — keyword: rail
- Blue Line Scooters — keyword: scooter
- Northside Power — keyword: power
- Clearwater Utility — keyword: water
- Fiber Net — keyword: fiber
- Metro Gas — keyword: gas
- Maple Court Apartments — keyword: maple
- Riverside Lofts — keyword: loft
- Oak Street Property — keyword: oak
- Starlight Cinema — keyword: cinema
- Vinyl Vault — keyword: vinyl
- Game Den — keyword: game
- Riverside Theater — keyword: theater
- Greenleaf Pharmacy — keyword: pharmacy
- Summit Dental — keyword: dental
- Wellness Clinic — keyword: wellness
- Clear Vision Optics — keyword: optics
- Paper Trail Supply — keyword: paper
- Desk Depot — keyword: desk
- Print Hub — keyword: print
- Cable Depot — keyword: cable

Rules:
1. If `vendor` exactly matches one of the 31 names above, copy it UNCHANGED.
2. Otherwise, find the vendor above whose keyword appears in the value (ignore case, spaces, and small typos), and return that vendor's exact Title Case name.
3. Trim leading/trailing spaces and fix ALL CAPS, lowercase, or mIxEd CaSe.

Examples:
- "STARLIGHT CINEMA" -> "Starlight Cinema"
- "mAPLE cOURT aPARTMENTS" -> "Maple Court Apartments"
- "  blue fork bistro" -> "Blue Fork Bistro"
- "rapi drail" -> "Rapid Rail"
- "whole harvest" -> "Whole Harvest Market"
- "northside pwr" -> "Northside Power"
- "green leaf pharmacy" -> "Greenleaf Pharmacy"

Return EVERY input row in order as a JSON array only. Do not add or remove rows.