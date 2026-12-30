<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=zooplus-scraper"><img src="images/banner.png" alt="Zooplus Scraper API by Piloterr – scrape Zooplus data as JSON" width="100%"></a>
</p>

# Zooplus Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=zooplus-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Zooplus Scraper API** lets you extract public data from Zooplus as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Zooplus Product API** — Get a Zooplus product by number or link: prices per pack size, stock, EAN, ingredients, rating and reviews as JSON.
- **Zooplus Search API** — Search a Zooplus country shop by keyword and get product cards with local prices, ratings and stock.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Zooplus Product API](#zooplus-product-api) | `/v2/zooplus/product` | 100 | Get a Zooplus product by number or link |
| [Zooplus Search API](#zooplus-search-api) | `/v2/zooplus/search` | 100 | Search a Zooplus country shop by keyword and get product cards with local prices, ratings and stock. Region defaults to France. |

## Table of contents

- [How it works](#how-it-works)
- [Zooplus Product API](#zooplus-product-api)
- [Zooplus Search API](#zooplus-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=zooplus-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Zooplus Product API

Get a Zooplus product by number or link: prices per pack size, stock, EAN, ingredients, rating and reviews as JSON.

`GET | POST https://api.piloterr.com/v2/zooplus/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Product number, product link or /shop/ path ending with the product number. A search link returns 400. |
| `region` | string | — | Shop: fr (default), de, uk, com and other country codes. A product link already picks the shop; a conflicting region returns 400. |
| `return_page_source` | boolean | — | Also return the raw HTML of the page. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/zooplus/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.zooplus.fr/shop/chats/croquettes_chat/iams_croquettes_chat/iams_adulte_croquettes_chat/705321",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ZooplusProduct = {
  ean?: string;
  url?: string;
  unit?: string;
  brand?: string;
  price?: number;
  title?: string;
  brands?: string[];
  images?: string[];
  rating?: number;
  region?: string;
  reviews?: {
    body?: string;
    date?: string;
    title?: string;
    votes?: number;
    author?: string;
    rating?: number;
    variant?: string;
    review_id?: number;
    verified_purchase?: boolean;
  }[];
  summary?: string;
  category?: string;
  currency?: string;
  in_stock?: boolean;
  variants?: {
    ean?: string;
    sku?: string;
    unit?: string;
    price?: number;
    badges?: string[];
    seller?: string;
    currency?: string;
    available?: boolean;
    discounts?: {
      type?: string;
      label?: string;
      price?: number;
      price_display?: string;
    }[];
    image_url?: string;
    article_id?: string;
    attributes?: {
      name?: string;
      value?: string;
    }[];
    supplement?: boolean;
    unit_price?: number;
    variant_id?: string;
    description?: string;
    constituents?: {
      name?: string;
      unit?: string;
      amount?: number;
    }[];
    price_display?: string;
    delivery_max_days?: number;
    delivery_min_days?: number;
    unit_price_display?: string;
  }[];
  image_url?: string;
  price_max?: number;
  price_min?: number;
  product_id?: string;
  unit_price?: number;
  breadcrumbs?: {
    url?: string;
    title?: string;
  }[];
  description?: string;
  ingredients?: string;
  review_count?: number;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.zooplus.fr/shop/chats/croquettes_chat/iams_croquettes_chat/iams_adulte_croquettes_chat/705321",
});

const response = await fetch(`https://api.piloterr.com/v2/zooplus/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ZooplusProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/zooplus/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.zooplus.fr/shop/chats/croquettes_chat/iams_croquettes_chat/iams_adulte_croquettes_chat/705321"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "ean": "8710255150550",
  "url": "https://www.zooplus.fr/shop/chats/croquettes_chat/iams_croquettes_chat/iams_adulte_croquettes_chat/705321",
  "unit": "kg",
  "brand": "IAMS",
  "price": 57.99,
  "title": "IAMS Advanced Nutrition Adult Sterilised poulet pour chat",
  "brands": [
    "IAMS"
  ],
  "images": [
    "https://media.zooplus.com/bilder/9/800/1_8710255150543_1_9.jpg",
    "https://media.zooplus.com/bilder/0/800/8710255150550_3_0.jpg"
  ],
  "rating": 4.3,
  "region": "fr",
  "reviews": [
    {
      "body": "Mes chats aiment, des croquettes de bonnes qualités sans se ruiner",
      "date": "2026-11-23",
      "title": "Équilibré",
      "votes": 0,
      "author": "example",
      "rating": 5,
      "variant": "Adult Sterilised poulet (2 x 10 kg)",
      "review_id": 15942070,
      "verified_purchase": false
    },
    {
      "body": "Mon chat aime beaucoup c'est croquettes. Bon rapport qualité prix.",
      "date": "2026-10-12",
      "title": "Mon chat aime beaucoup c'est croquettes",
      "votes": 0,
      "author": "example",
      "rating": 5,
      "variant": "10 kg",
      "review_id": 15828596,
      "verified_purchase": false
    }
  ],
  "summary": "Croquettes savoureuses pour chat stérilisé, au poulet, recette allégée en graisses, sans blé, avec des acides gras oméga, des prébiotique…",
  "category": "Chat > Croquettes pour chat > IAMS",
  "currency": "EUR",
  "in_stock": true,
  "variants": [
    {
      "ean": "8710255150550",
      "sku": "705321.0",
      "unit": "kg",
      "price": 57.99,
      "badges": [
        "autoshipment"
      ],
      "seller": "example",
      "currency": "EUR",
      "available": true,
      "discounts": [
        {}
      ],
      "image_url": "https://media.zooplus.com/bilder/7/800/83706_pla_iams_vitality_catadult_sterilised_huhn_hs_01_7.jpg",
      "article_id": "2518069",
      "attributes": [
        {},
        {}
      ],
      "supplement": false,
      "unit_price": 2.9,
      "variant_id": "0",
      "description": "2 x 10 kg",
      "constituents": [
        {},
        {}
      ],
      "price_display": "57,99 €",
      "delivery_max_days": 4,
      "delivery_min_days": 2,
      "unit_price_display": "2,90 € / kg"
    }
  ],
  "image_url": "https://media.zooplus.com/bilder/9/800/1_8710255150543_1_9.jpg",
  "price_max": 57.99,
  "price_min": 13.29,
  "product_id": "705321",
  "unit_price": 2.9,
  "breadcrumbs": [
    {
      "url": "https://www.zooplus.fr/",
      "title": "zooplus.fr"
    },
    {
      "url": "https://www.zooplus.fr/shop/chats",
      "title": "Chat"
    }
  ],
  "description": "Avec leur recette équilibrée composée de poulet et de dinde savoureux et de suppléments riches en substances vitales, les croquettes IAMS…",
  "ingredients": "Ingrédients :\npoulet et dinde déshydratés (35 %, dont 21 % de poulet, source naturelle de taurine), maïs, poulet frais (9%), sorgho, orge…",
  "review_count": 185
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `ean` | string | EAN of the selected pack size |
| `url` | string | Product page link |
| `unit` | string | Unit of the unit price |
| `brand` | string | Main brand |
| `price` | number | Price of the selected pack size |
| `title` | string | Product title |
| `brands` | string[] | All brands of the product |
| `images` | string[] | Image links |
| `rating` | number | Average rating out of 5 |
| `region` | string | Shop code |
| `reviews[]` | object[] | Customer reviews found on the page |
| `reviews[].body` | string |  |
| `reviews[].date` | string |  |
| `reviews[].title` | string |  |
| `reviews[].votes` | integer |  |
| `reviews[].author` | string |  |
| `reviews[].rating` | integer |  |
| `reviews[].variant` | string |  |
| `reviews[].review_id` | integer |  |
| `reviews[].verified_purchase` | boolean |  |
| `summary` | string | Short presentation |
| `category` | string | Category path |
| `currency` | string | Currency of the prices |
| `in_stock` | boolean | Selected pack size available |
| `variants[]` | object[] | Pack sizes with price, stock, EAN, delivery, discounts and nutrients |

## Zooplus Search API

Search a Zooplus country shop by keyword and get product cards with local prices, ratings and stock. Region defaults to France.

`GET | POST https://api.piloterr.com/v2/zooplus/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a Zooplus search results link. |
| `region` | string | — | Country shop, France by default. With a search link the shop comes from the link, and naming another one returns 400. |
| `page` | number | — | Result page, starting at 1. |
| `return_page_source` | boolean | — | Return the HTML of the page in result instead of the parsed cards. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/zooplus/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "croquettes",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ZooplusSearch = {
  results?: Record<string, unknown>[];
  pagination?: Record<string, unknown>;
};

const params = new URLSearchParams({
  "query": "croquettes",
});

const response = await fetch(`https://api.piloterr.com/v2/zooplus/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ZooplusSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/zooplus/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "croquettes"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
"{\"results\":[{\"product_id\":\"1005160\",\"variant_id\":\"6\",\"article_id\":\"6464136\",\"sku\":\"1005160.6\",\"title\":\"Eukanuba Special Care Digestion Se…"
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results` | object[] | Product cards of the page: identifiers (product_id, variant_id, article_id, sku), title, url, region, currency, brand and brands (empty when the card names none |
| `pagination` | object | page, per_page, total_results, total_pages and next, the link of the following page or null. |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Zooplus plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=zooplus-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Zooplus?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/zooplus/product` **100**, `/v2/zooplus/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=zooplus-scraper) for plans.

### What data does the Zooplus API return?

Each endpoint returns structured JSON: **Zooplus Product** — `ean`, `url`, `unit`, `brand`, `price`, `title`; **Zooplus Search** — `results`, `pagination`.

### How do I paginate Zooplus results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=zooplus-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=zooplus-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=zooplus-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=zooplus-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Zooplus is a trademark of its respective owner. This repository is not affiliated with or endorsed by Zooplus. Examples are released under the MIT license.</sub>
