# data-json-api

A static, read-only JSON API serving content for
[ricotandrio/personal-website](https://github.com/ricotandrio/personal-website).
Files are hosted in this repository and served through GitHub's raw content CDN.

- **Base URL:** `https://raw.githubusercontent.com/ricotandrio/data-json-api/main/personal-website`

## Endpoints

| Endpoint | Returns |
|---|---|
| `GET /articles.json` | All articles (metadata) |
| `GET /articles/{id}.md` | One article's Markdown content |

### List articles

````bash
curl -X GET https://raw.githubusercontent.com/ricotandrio/data-json-api/main/personal-website/articles.json
````

````json
{
  "articles": [
    {
      "id": "comparative-analysis-covid-19-classification-indonesia",
      "title": "Comparative Analysis of COVID-19 Classification in Indonesia with Naïve Bayes, SVM, and K-Nearest Neighbors Algorithm",
      "date": "2024-06-01",
      "summary": "A comparative research study evaluating Naïve Bayes, SVM, and KNN for COVID-19 classification in Indonesia.",
      "tags": ["machine-learning", "covid-19", "classification", "naive-bayes", "svm", "knn"],
      "body": "https://raw.githubusercontent.com/ricotandrio/data-json-api/main/personal-website/articles/comparative-analysis-covid-19-classification-indonesia.md"
    }
  ]
}
````

### Get an article's content

Returns raw Markdown with YAML front matter. This is the URL found in an article's `body` field.

````bash
curl -X GET https://raw.githubusercontent.com/ricotandrio/data-json-api/main/personal-website/articles/comparative-analysis-covid-19-classification-indonesia.md
````

````markdown
---
title: "Comparative Analysis of COVID-19 Classification in Indonesia with Naïve Bayes, SVM, and K-Nearest Neighbors Algorithm"
date: "2024-09-13"
summary: "A comparative analysis of machine learning algorithms for COVID-19 classification in Indonesia."
tags: ["research", "machine learning", "COVID-19"]
---

# Comparative Analysis of COVID-19 Classification in Indonesia with Naïve Bayes, SVM, and K-Nearest Neighbors Algorithm

This article was part of my research study course at university.

Read more on [Notion Site](https://ricotandrio.notion.site/Comparative-Analysis-of-COVID-19-Classification-in-Indonesia-with-Na-ve-Bayes-SVM-and-K-Nearest-Ne-1005a747949b804f968cd32e3d3385ea).
````

## Schema

**Response object**

| Field | Type | Required | Description |
|---|---|---|---|
| `articles` | `Article[]` | Yes | List of articles. May be empty. |

**Article**

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Unique URL-safe slug. Matches the `.md` filename. |
| `title` | `string` | Yes | Article title. |
| `date` | `string` | Yes | Publication date, `YYYY-MM-DD`. |
| `summary` | `string` | No | Short description for list views. |
| `tags` | `string[]` | No | Lowercase, hyphenated topic tags. |
| `body` | `string` | No | URL to a raw `.md` file. |

## Notes

- Raw files are served as `text/plain`. Parse with `res.json()` or `JSON.parse` regardless of the header.
- GitHub's CDN caches raw files for a few minutes, so new commits may take a short while to appear.

## Adding an article

1. Create `personal-website/articles/<id>.md`.
2. Add an entry with the same `id` to `personal-website/articles.json`, with `body` set to the raw URL of that file.
3. Commit and push to `main`.
