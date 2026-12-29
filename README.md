<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-nordstrom"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Nordstrom Scraper for Python. Product listings and search." width="100%">
  </picture></a>
</p>

# Nordstrom Scraper for Python

Pass a search URL to `scrape_search` to retain your filters. Use `scrape_products` to check a list of product pages.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-nordstrom) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/nordstorm-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [nordstorm.py](nordstorm.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_products` | `urls` | None |
| `scrape_search` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "labelId": {"type": "string"},
      "labelDisplayName": {"type": "string"},
      "webPathAlias": {"type": "string"},
      "copyProductTitle": {"type": "string"},
      "coreProducts": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "coreProductId": {"type": "string"},
            "coreChoices": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "coreChoiceId": {"type": "string"},
                  "displayColorDescription": {"type": "string"}
                }
              }
            }
          }
        }
      },
      "propositions": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "sellingRetailPriceRange": {
              "type": "object",
              "properties": {"min": {"type": "string"}, "max": {"type": "string"}}
            }
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · id, title, type, typeParent</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "title": {"type": "string"},
      "type": {"type": ["string", "null"]},
      "typeParent": {"type": ["string", "null"]},
      "brand": {
        "type": "object",
        "properties": {
          "brandName": {"type": ["string", "null"]},
          "brandUrl": {"type": ["string", "null"]},
          "labelId": {"type": ["string", "null"]}
        }
      },
      "description": {"type": "string"},
      "features": {"type": "array", "items": {"type": "string"}},
      "gender": {"type": ["string", "null"]},
      "media": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "colorCode": {"type": "string"},
            "colorName": {"type": ["string", "null"]},
            "urls": {"type": "array", "items": {"type": "string"}}
          }
        }
      },
      "variants": {"type": "object"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/nordstorm-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
