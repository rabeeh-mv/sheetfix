# SheetFix

Free browser-based CSV utilities. No backend or database.

## Tools
Remove duplicates, trim whitespace, remove empty rows, sort by first column, CSV to JSON and transpose.

## Run locally
Use `python -m http.server 8000` and open http://localhost:8000. Run `npm test` with Node.js 22 for core tests.

## Vercel
Import this repository, choose Other as framework, leave build command empty and use the repository root as output directory.

## Limitations
CSV/TSV only, 10 MB file upload limit, exact row duplicate matching, first-column sorting. No direct XLSX support. Individual SEO landing pages and monetization are future work. Keep a backup of original data; spreadsheet applications may interpret formula-like CSV values as formulas.
