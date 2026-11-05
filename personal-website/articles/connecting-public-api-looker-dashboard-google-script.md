# Connecting a Public API to Google Looker Dashboard with Google Script

This guide walks through connecting a public API to Google Looker Studio by using Google Apps Script to fetch, transform, and expose data in a report-friendly format.

## What you will build

- A Google Apps Script endpoint that requests API data
- A normalized output structure for reporting
- A Looker Studio data source connected to the script output

## Main steps

1. Select a public API and inspect its response schema.
2. Create a Google Apps Script project and write fetch logic.
3. Parse and reshape JSON fields for analytics use.
4. Publish the script endpoint.
5. Connect the endpoint to Looker Studio and map fields.

## Best practices

- Handle errors and empty responses gracefully
- Cache responses when appropriate
- Keep field names stable for dashboard compatibility
