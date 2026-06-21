# 🏠 Zillow Price History Scraper (vulnv/zillow-price-history-scraper)

Extract **Zillow property** data and full **price history**—list price, beds/baths, square footage, Zestimate, and tax history—from any listing URL.

> ▶️ **Run it now on Apify:** **[Zillow Price History Scraper](https://apify.com/vulnv/zillow-price-history-scraper?fpr=redditscrapers)**

---

## 🚀 Features

- Scrape **address, price, beds, baths, sqft**
- Pull the complete **price/sale history**
- Capture **Zestimate and tax history**
- Works from any Zillow **homedetails URL**
- Structured JSON for analysis

---

## 💡 Example: Run via Apify API (Python)

```python
from apify_client import ApifyClient

# 1. Install:
# pip install apify-client

# 2. Initialize (get your token at https://apify.com?fpr=redditscrapers):
client = ApifyClient("<YOUR_API_TOKEN>")

# 3. Configure input:
run_input = {
    "urls": [
        {
            "url": "https://www.zillow.com/homedetails/8305-Blue-Heron"
        }
    ],
    "limit": 5
}

# 4. Execute actor:
run = client.actor("vulnv/zillow-price-history-scraper").call(run_input=run_input)

# 5. Fetch results:
dataset_id = run["defaultDatasetId"]
for item in client.dataset(dataset_id).iterate_items():
    print(item)
```

---

## 🔧 Input

| Parameter | Type | Description |
|-----------|------|-------------|
| `urls` | array | Objects with a Zillow homedetails `url` |
| `limit` | integer | Maximum number of properties to return |

---

## 🔍 Output Example (JSON)

```json
[
  {
    "address": "8305 Blue Heron Dr, ...",
    "price": 525000,
    "bedrooms": 4,
    "bathrooms": 3,
    "living_area_sqft": 2480,
    "zestimate": 531200,
    "price_history": [
      {
        "date": "2024-08-01",
        "event": "Listed for sale",
        "price": 525000
      }
    ]
  }
]
```

---

## 🎯 Use Cases

- **Real estate analysis**: study price trends per property
- **Investment research**: compare Zestimate vs list price
- **Market reports**: aggregate history across listings
- **Lead generation**: identify recently listed homes

---

## 📡 Programmatic Access & API

- **Python / JavaScript SDK, CLI, and HTTP API** — see the [API docs](https://apify.com/vulnv/zillow-price-history-scraper/api/python?fpr=redditscrapers)
- **OpenAPI** definition — [openapi](https://apify.com/vulnv/zillow-price-history-scraper/api/openapi?fpr=redditscrapers)
- **MCP server** for real-time AI-agent integration — [MCP](https://apify.com/vulnv/zillow-price-history-scraper/api/mcp?fpr=redditscrapers)

---

## 🧠 Why Choose This Actor?

- ✅ No login or platform API token required
- ✅ Clean, structured JSON output
- ✅ Export to **JSON, CSV, Excel, XML**
- ✅ Fully SDK & REST compatible via the Apify ecosystem
- ✅ Built-in Apify Proxy support to avoid blocks

---

## 📦 Getting Started

1. **[Create a free Apify account](https://apify.com?fpr=redditscrapers)**
2. Open the actor: **[Zillow Price History Scraper](https://apify.com/vulnv/zillow-price-history-scraper?fpr=redditscrapers)**
3. Paste your input and click **Run** — or call it via the API above
4. Export your data in JSON, CSV, or Excel

---

## 🔗 Learn More

- ▶️ **[Run Zillow Price History Scraper on Apify](https://apify.com/vulnv/zillow-price-history-scraper?fpr=redditscrapers)**
- 📘 [API & Python examples](https://apify.com/vulnv/zillow-price-history-scraper/api/python?fpr=redditscrapers)
- 🤖 [MCP server for AI agents](https://apify.com/vulnv/zillow-price-history-scraper/api/mcp?fpr=redditscrapers)
- 🆕 [Create your free Apify account](https://apify.com?fpr=redditscrapers)

---

*Powered by [Apify](https://apify.com?fpr=redditscrapers) — the full-stack web scraping & automation platform.*
