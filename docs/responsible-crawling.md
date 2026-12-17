# Responsible crawling

CartIQ Crawler identifies itself on every HTTP and browser-rendered request. This lets site operators understand who is accessing their service and how to contact the operator.

## Identify the crawler

The default User-Agent is:

~~~text
CartIQCrawler/0.1.0 (+https://github.com/cartiq-ai/cartiq-crawler)
~~~

Set a descriptive identity in the deployment environment:

~~~dotenv
CRAWLER_USER_AGENT=CartIQCrawler/1.2.0 (+https://crawler.example.com/about)
CRAWLER_CONTACT_URL=https://crawler.example.com/contact
~~~

CRAWLER_USER_AGENT replaces the default. If CRAWLER_CONTACT_URL is set, the crawler appends it as an additional +URL token. Use a stable URL monitored by the team operating the crawler. The same resulting value is sent by the sitemap aiohttp client, worker page-fetch sessions and Playwright browser contexts.

## Politeness and per-domain controls

Configure each domain with the existing domain settings:

- rate_limit_type and rate_limit_value define the request rate limit.
- page_frequency controls how often a page is revisited.
- sitemap_frequency controls sitemap refresh cadence.

Start conservatively. A practical initial policy is one request per second per domain and a page revisit frequency no shorter than 60 seconds, then adjust only when the site owner and capacity allow it. These are operational starting points, not guarantees that a site's infrastructure can sustain the rate. Reduce concurrency and frequency on 429/503 responses and respect Retry-After.

The crawler's rate limiter applies per domain using the configured rate limit. Do not use concurrency as a substitute for a rate policy.

## robots.txt

robots.txt handling is tracked separately in [issue #26](https://github.com/cartiq-ai/cartiq-crawler/issues/26). Until that work is implemented and verified, operators must not assume this crawler enforces robots.txt directives. Check each site's robots.txt and terms before enabling a domain, and do not crawl disallowed paths.

## Stored page data

For each crawled URL, the application persists URL/domain metadata, crawl status and timestamps, HTTP status, and a crawl-log record. Successful page content is compressed and stored with its crawl log for downstream parsing. Sitemap metadata and discovered URLs are stored in the sitemap crawler's SQLite database.

## Site-owner requests and opt-out

If a site owner asks for crawling to stop, identify the affected domain in the domain-management data and deactivate it (set its active flag to false). The worker checks this flag before fetching a URL. Record the request and the date it was applied, and ensure queued work for that domain is not reactivated. Operators can also contact the project through its repository if they need help identifying a deployment.
