# Bank Statement Extractor

A browser-based financial data automation tool that extracts transaction data from PDF bank statements with the Anthropic Claude API, normalizes the output, and prepares clean tabular data for Google Sheets.

This project is designed as a practical ML/data automation portfolio piece: it combines prompt-engineered document parsing, deterministic post-processing rules, and analyst-friendly export workflows.

## What It Does

- Accepts one or more PDF bank statements via drag-and-drop.
- Sends each PDF to Claude for structured transaction extraction.
- Normalizes output fields (date, money in/out, account metadata, categories).
- Applies rule-based category/account-type correction for consistent downstream analytics.
- Supports filtering and searching extracted transactions in the UI.
- Exports clean CSV for direct import into Google Sheets.

## Tech Stack

- **JavaScript (Vanilla)** - client-side parsing flow, UI logic, post-processing
- **Anthropic Claude API** - PDF understanding + transaction extraction to JSON
- **Google Sheets workflow** - CSV output intended for Sheets ingestion (manual import or API-based automation)
- **HTML/CSS** - lightweight, dependency-free interface

## Project Structure

```text
.
├── index.html                      # Friendly root entry point
├── bank-statement-extractor.html   # Main single-page app
├── README.md
├── .gitignore
└── docs/
    └── google-sheets-setup.md      # Options for Sheets integration
```

## How It Works

1. User uploads one or more PDF bank statements.
2. The app converts each PDF to base64 in-browser.
3. A structured extraction prompt is sent to Claude with the PDF attached.
4. Returned JSON is validated and repaired (if mildly malformed).
5. Transactions are normalized and categorized with deterministic rules.
6. Results are displayed in a filterable table and exportable to CSV.

## Run Locally

Because this is a static web app, no package install is required.

1. Clone the repo.
2. Open `index.html` (or `bank-statement-extractor.html`) in your browser.
3. Paste your Anthropic API key in the UI when prompted.
4. Drop statement PDFs and click **Extract transactions**.

## Google Sheets Integration

Current implementation exports CSV for Google Sheets ingestion.

You can integrate with the Google Sheets API in two common ways:

- **Manual import:** `File -> Import` in Google Sheets using the exported CSV.
- **Automated path:** send CSV/JSON to a Google Apps Script Web App that writes rows using the Sheets API.

See `docs/google-sheets-setup.md` for setup notes.

## Security and Privacy Notes

- No API keys are hardcoded in source.
- API keys are entered at runtime and can be kept only in session storage.
- Do not commit real bank statements, API keys, or generated CSVs containing private data.
- Use sample/redacted PDFs for demos and portfolio screenshots.

## Resume-Friendly Highlights

- Prompt design for high-precision document extraction
- Reliable schema enforcement + JSON recovery strategy
- Rule-based normalization layer for consistent analytics
- End-to-end automation from unstructured PDF to spreadsheet-ready data

## Future Improvements

- Direct Google Sheets API write with OAuth (no manual import step)
- Batch job history and run summaries
- Unit tests for normalization and category inference rules
- Optional backend proxy for API calls in production environments

## Disclaimer

This tool is for educational and workflow-automation purposes. Validate extracted financial data before operational or accounting use.
