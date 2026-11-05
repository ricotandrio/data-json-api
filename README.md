# data-json-api

This repository hosts a public JSON endpoint for article data consumed by `ricotandrio/personal-website`.

## Endpoint URL

Use this URL for `VITE_ARTICLES_JSON_URL`:

`https://raw.githubusercontent.com/ricotandrio/data-json-api/copilot/remove-repo-content-and-create-json-endpoint/personal-website/articles.json`

## Response schema

Top-level object:

- `articles`: array of article objects

Each article object:

- `slug` (string, required)
- `title` (string, required)
- `date` (string, required, `YYYY-MM-DD`)
- `summary` (string, optional)
- `tags` (string[], optional)
- `body` (string markdown, optional)

## Example payload (1 item)

```json
{
  "articles": [
    {
      "slug": "connecting-public-api-looker-dashboard-google-script",
      "title": "Connecting a Public API to Google Looker Dashboard with Google Script: A Step-by-Step Guide",
      "date": "2024-09-01",
      "summary": "A practical guide to integrating a public API into Google Looker Studio using Google Apps Script as a data bridge.",
      "tags": ["api", "looker-studio", "google-apps-script", "dashboard", "data-integration"],
      "body": "# Connecting a Public API to Google Looker Dashboard with Google Script\n\n..."
    }
  ]
}
```

## robots

`/robots.txt` blocks indexing:

```txt
User-agent: *
Disallow: /
```
