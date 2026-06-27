# GrocrSmart

This repository will host an API that pulls pricing data from grocery store websites.

Planned features

- REST API to request and return product pricing for specified stores and products.
- Multiple "scrapers" per supported grocery site. Scrapers will be small modules that can use either requests+BeautifulSoup, Scrapy, or Playwright for JS-heavy sites.
- Caching layer (Redis) and rate-limiting to avoid hammering store sites.
- Pluggable extractor interface so new stores can be added easily.
- Background worker (e.g., Celery or RQ) to periodically refresh prices.

Tech choices (initial proposal)

- Language: Python 3.11+
- API framework: FastAPI
- HTTP client: httpx / requests
- HTML parsing: BeautifulSoup (bs4) for simple sites; Playwright for JS-driven sites
- Background tasks: Celery with Redis broker or FastAPI's background tasks for small scale
- Storage: PostgreSQL for persistent data; Redis for cache

API design (initial)

GET /price?store=<store>&query=<product>
- Returns best match product(s) with price, unit price, URL, and timestamp.

GET /stores
- Returns list of supported stores and metadata.

POST /scrapers
- Admin endpoint to add or enable scrapers (protected).

Data model (example)

{
  "store": "example-grocery",
  "product_name": "1% Milk, 1L",
  "price": 3.49,
  "unit_price": 3.49,
  "currency": "USD",
  "url": "https://store.example.com/product/123",
  "fetched_at": "2026-06-27T12:00:00Z"
}

Next steps I will take if you want me to implement the API now:

1. Add a minimal FastAPI app and dependencies (pyproject.toml or requirements.txt).
2. Implement a basic extractor interface and a demo scraper module for one example site using requests+BeautifulSoup.
3. Add an endpoint GET /price that calls the demo scraper and returns structured output.
4. Add tests and CI workflow.

Tell me which stores you want supported first and whether you prefer Playwright (for JS-heavy sites) or requests-based scrapers. If you want, I can proceed and create the project skeleton and a demo scraper now.
