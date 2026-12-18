<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="H&M Scraper API by Piloterr – scrape H&M data as JSON" width="100%"></a>
</p>

# H&M Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr H&M Scraper API** lets you extract public data from H&M as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **H&M Product API** — Read an H&M product, including the selling price, colors, and sizes in stock.
- **H&M Search API** — Search H&M by keyword and return product cards with the current selling price.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [H&M Product API](#hm-product-api) | `/v2/hm/product` | 200 | Read an H&M product, including the selling price, colors, and sizes in stock. |
| [H&M Search API](#hm-search-api) | `/v2/hm/search` | 200 | Search H&M by keyword and return product cards with the current selling price. |

## Table of contents

- [How it works](#how-it-works)
- [H&M Product API](#hm-product-api)
- [H&M Search API](#hm-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## H&M Product API

Read an H&M product, including the selling price, colors, and sizes in stock.

`GET | POST https://api.piloterr.com/v2/hm/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | H&M product URL or an article code. |
| `locale` | string | — | Store used when query is an article code. fr_fr (default) or en_us. A full URL keeps its own locale. |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed product. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/hm/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www2.hm.com/fr_fr/productpage.1358282001.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HMProduct = {
  url?: string;
  brand?: string;
  color?: string;
  image?: string;
  price?: number;
  sizes?: {
    id?: string;
    label?: string;
    in_stock?: boolean;
    low_stock?: boolean;
  }[];
  title?: string;
  colors?: {
    url?: string;
    name?: string;
    price?: number;
    article_code?: string;
    price_display?: string;
    compare_at_price?: unknown;
  }[];
  locale?: string;
  category?: string;
  currency?: string;
  in_stock?: boolean;
  product_id?: string;
  coming_soon?: boolean;
  description?: string;
  article_code?: string;
  price_display?: string;
  compare_at_price?: unknown;
};

const params = new URLSearchParams({
  "query": "https://www2.hm.com/fr_fr/productpage.1358282001.html",
});

const response = await fetch(`https://api.piloterr.com/v2/hm/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HMProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/hm/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www2.hm.com/fr_fr/productpage.1358282001.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www2.hm.com/fr_fr/productpage.1358282001.html",
  "brand": "H&M",
  "color": "Gris foncé chiné",
  "image": "https://image.hm.com/assets/hm/fb/25/fb250a2e95579dadf4aeed00b9425b45902cbe8c.jpg",
  "price": 34.99,
  "sizes": [
    {
      "id": "1358282001002",
      "label": "XS",
      "in_stock": true,
      "low_stock": false
    },
    {
      "id": "1358282001003",
      "label": "S",
      "in_stock": true,
      "low_stock": false
    }
  ],
  "title": "Robe en maille avec jupe évasée",
  "colors": [
    {
      "url": "https://www2.hm.com/fr_fr/productpage.1358282001.html",
      "name": "Gris foncé chiné",
      "price": 34.99,
      "article_code": "1358282001",
      "price_display": "34,99 €",
      "compare_at_price": null
    },
    {
      "url": "https://www2.hm.com/fr_fr/productpage.1358282002.html",
      "name": "Beige ancien",
      "price": 24.5,
      "article_code": "1358282002",
      "price_display": "24,50 €",
      "compare_at_price": 34.99
    }
  ],
  "locale": "fr_fr",
  "category": "ladies_dresses_flared",
  "currency": "EUR",
  "in_stock": true,
  "product_id": "1358282",
  "coming_soon": false,
  "description": "Robe courte et ajustée en douce maille enrichie d'une touche de laine.",
  "article_code": "1358282001",
  "price_display": "34,99 €",
  "compare_at_price": null
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string |  |
| `brand` | string |  |
| `color` | string |  |
| `image` | string |  |
| `price` | number |  |
| `sizes[]` | object[] |  |
| `sizes[].id` | string |  |
| `sizes[].label` | string |  |
| `sizes[].in_stock` | boolean |  |
| `sizes[].low_stock` | boolean |  |
| `title` | string |  |
| `colors[]` | object[] |  |
| `colors[].url` | string |  |
| `colors[].name` | string |  |
| `colors[].price` | number |  |
| `colors[].article_code` | string |  |
| `colors[].price_display` | string |  |
| `colors[].compare_at_price` | null |  |
| `locale` | string |  |
| `category` | string |  |
| `currency` | string |  |
| `in_stock` | boolean |  |
| `product_id` | string |  |
| `coming_soon` | boolean |  |
| `description` | string |  |

## H&M Search API

Search H&M by keyword and return product cards with the current selling price.

`GET | POST https://api.piloterr.com/v2/hm/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or an H&M search URL. |
| `locale` | string | — | Store locale. fr_fr (default) or en_us. A full URL keeps its own locale. |
| `page` | number | — | Page number, starting at 1. |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed search. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/hm/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "robe",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HMSearch = {
  results?: {
    url?: string;
    brand?: string;
    image?: string;
    price?: number;
    sizes?: {
      id?: string;
      label?: string;
      stock?: number;
    }[];
    title?: string;
    locale?: string;
    currency?: string;
    article_code?: string;
    price_display?: string;
    is_out_of_stock?: boolean;
    compare_at_price?: unknown;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "robe",
});

const response = await fetch(`https://api.piloterr.com/v2/hm/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HMSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/hm/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "robe"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www2.hm.com/fr_fr/productpage.1358282001.html",
      "brand": "H&M",
      "image": "https://image.hm.com/assets/hm/fb/25/fb250a2e95579dadf4aeed00b9425b45902cbe8c.jpg",
      "price": 34.99,
      "sizes": [
        {},
        {}
      ],
      "title": "Robe en maille avec jupe évasée",
      "locale": "fr_fr",
      "currency": "EUR",
      "article_code": "1358282001",
      "price_display": "34,99 €",
      "is_out_of_stock": false,
      "compare_at_price": null
    }
  ],
  "pagination": {
    "next": "https://www2.hm.com/fr_fr/search-results.html?q=robe&page=2",
    "page": 1,
    "per_page": 36,
    "total_pages": 128,
    "total_results": 4597
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].sizes[]` | object[] |  |
| `results[].title` | string |  |
| `results[].locale` | string |  |
| `results[].currency` | string |  |
| `results[].article_code` | string |  |
| `results[].price_display` | string |  |
| `results[].is_out_of_stock` | boolean |  |
| `results[].compare_at_price` | null |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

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
- **One API key, hundreds of sources** — H&M plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape H&M?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/hm/product` **200**, `/v2/hm/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the H&M API return?

Each endpoint returns structured JSON: **H&M Product** — `url`, `brand`, `color`, `image`, `price`, `sizes[]`; **H&M Search** — `results[]`, `results[].url`, `results[].brand`, `results[].image`, `results[].price`, `results[].sizes[]`.

### How do I paginate H&M results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `locale` — see the parameter tables above for accepted values.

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
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>H&M is a trademark of its respective owner. This repository is not affiliated with or endorsed by H&M. Examples are released under the MIT license.</sub>
