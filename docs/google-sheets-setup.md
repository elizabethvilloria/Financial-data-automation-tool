# Google Sheets Setup Options

This project currently exports transaction data as CSV. You can move that data into Google Sheets with either a manual or automated workflow.

## Option 1: Manual Import (Fastest)

1. Run extraction in the app.
2. Click **Download CSV**.
3. In Google Sheets, open your target sheet.
4. Use **File -> Import -> Upload** and select the CSV.
5. Choose "Replace current sheet" or "Append to current sheet" depending on your workflow.

## Option 2: Automated Import via Google Apps Script

Use Apps Script as a lightweight API layer to write rows into a target spreadsheet.

### High-level flow

1. Create a Google Sheet and note its spreadsheet ID.
2. Create an Apps Script project bound to the sheet.
3. Add a `doPost(e)` endpoint that accepts JSON rows.
4. Publish as a Web App.
5. Send extracted rows from the web app to that endpoint.

### Example Apps Script (server side)

```javascript
function doPost(e) {
  const payload = JSON.parse(e.postData.contents || "{}");
  const rows = Array.isArray(payload.rows) ? payload.rows : [];
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Transactions");

  if (!sheet) {
    return ContentService.createTextOutput(
      JSON.stringify({ ok: false, error: "Sheet not found" })
    ).setMimeType(ContentService.MimeType.JSON);
  }

  if (rows.length) {
    sheet.getRange(sheet.getLastRow() + 1, 1, rows.length, rows[0].length).setValues(rows);
  }

  return ContentService.createTextOutput(
    JSON.stringify({ ok: true, inserted: rows.length })
  ).setMimeType(ContentService.MimeType.JSON);
}
```

## Security Tips

- Never hardcode OAuth credentials, service-account keys, or API tokens in client-side code.
- Store secrets in Apps Script properties or a backend secret manager.
- Use redacted/sample financial files when demonstrating portfolio work.
