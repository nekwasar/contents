---
title: "Ceche API Documentation | Domain Intelligence API | Ceche"
description: "Access the Ceche API for domain valuations, SEO metrics, trademark screening, and market data. RESTful API with 10,000 calls/day for Enterprise."
---
# Ceche API

## Programmatic Access to Domain Intelligence

The Ceche API provides programmatic access to the same data that powers the Ceche dashboard, including domain valuations, SEO metrics, trademark screening results, marketplace data, and market trends. The API is a RESTful service that returns JSON responses. It is designed for domain investors automating portfolio management, SEO agencies integrating domain data into client workflows, and development teams building domain-related applications.

The API serves over 2.4 million requests per day across all users. It is hosted on a global CDN with 99.97% uptime over the last 12 months. Rate limits are enforced per API key to ensure fair usage. Premium Enterprise subscribers receive 10,000 API calls per day; Premium Startup subscribers receive 500 calls per day. Free account users do not have API access.

All API documentation is maintained in the Ceche [Help Center](/resources/help-center) and is updated within 48 hours of any endpoint change. If you need assistance with integration, contact our enterprise support team through the [Contact](/resources/contact) page.

## Authentication

All API requests require an API key passed in the `Authorization` header as a Bearer token. Generate your API key in Account Settings > API Keys. Each account may have up to 3 active API keys. Keys can be revoked at any time without affecting other keys.

**Request Format:**
```
GET /v1/valuation/{domain}
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

**Response Format:**
All responses are returned in JSON format with the following standard structure:
```json
{
  "status": "success",
  "data": { ... },
  "meta": {
    "request_id": "req_abc123",
    "timestamp": "2026-06-28T14:30:00Z",
    "rate_limit_remaining": 9847
  }
}
```

Error responses include a descriptive error message, an error code, and a link to the relevant documentation section. Common error codes are documented in the Error Handling section below.

## Rate Limits

| Plan | Daily Limit | Requests/Minute | Burst Limit |
|---|---|---|---|
| Premium Startup | 500 | 10 | 20 |
| Premium Enterprise | 10,000 | 200 | 500 |

Rate limit headers are included in every API response:
- `X-RateLimit-Limit`: Maximum requests allowed per day
- `X-RateLimit-Remaining`: Requests remaining in current day
- `X-RateLimit-Reset`: UTC timestamp when daily limit resets
- `X-RateLimit-RPM-Remaining`: Requests remaining in current minute

If you exceed your rate limit, the API returns a 429 Too Many Requests response with a `Retry-After` header indicating when you can resume requests. Premium Enterprise subscribers with custom rate limit requirements should contact their account manager.

## Endpoints

### Domain Valuation

**GET /v1/valuation/{domain}**

Returns the Ceche 16-Dimension valuation for a single domain. The response includes the total valuation (USD), individual dimension scores, and a confidence interval.

**Parameters:**
- `domain` (path, required): The domain name to value (e.g., "example.com")
- `include_comparables` (query, optional): Include comparable sales data. Default: false.
- `include_history` (query, optional): Include 12-month valuation history. Default: false.

**Example Response:**
```json
{
  "domain": "example.com",
  "valuation": 12400,
  "confidence_interval": [10500, 14800],
  "dimensions": {
    "character_count": 85,
    "pronounceability": 92,
    "semantic_clarity": 78,
    "lexical_uniqueness": 65,
    "backlink_profile": 45,
    "organic_traffic": 38,
    "domain_age": 72,
    "tld_authority": 95,
    "comparable_sales": 82,
    "search_demand": 68,
    "industry_trend": 71,
    "buyer_intent": 74,
    "brand_potential": 88,
    "emotional_resonance": 70,
    "social_media_availability": 60,
    "trademark_risk": 90
  },
  "raw_score": 74.2
}
```

### Bulk Valuation

**POST /v1/valuations/batch**

Returns valuations for up to 100 domains in a single request. The response includes individual valuations for each domain and a summary with total estimated portfolio value.

**Request Body:**
```json
{
  "domains": ["example.com", "sample.net", "test.io"],
  "include_comparables": false
}
```

**Response:** Returns an array of valuation objects, one per domain, plus a summary object with total value, average value, and median value.

### SEO Metrics

**GET /v1/seo/{domain}**

Returns SEO metrics for a domain, including Domain Rating, referring domains count, organic traffic estimate, top keyword rankings, and Ceche SEO Score.

**Parameters:**
- `domain` (path, required): The domain name to analyze
- `include_keywords` (query, optional): Include top 20 keyword rankings. Default: true.
- `include_backlinks` (query, optional): Include top 10 referring domains. Default: false.

**Response Fields:**
- `domain_rating`: Authority score (0-100)
- `referring_domains`: Total number of unique referring domains
- `organic_traffic_monthly`: Estimated monthly organic visitors
- `seo_score`: Ceche composite SEO score (0-100)
- `top_keywords`: Array of keyword rankings with position and search volume
- `traffic_trend`: "growing", "stable", or "declining"

### Trademark Screening

**POST /v1/trademark/screen**

Screens a domain name against USPTO and WIPO trademark databases. Returns potential conflicts scored by severity.

**Request Body:**
```json
{
  "domain": "example.com",
  "check_uspto": true,
  "check_wipo": true
}
```

**Response Fields:**
- `conflicts`: Array of potential trademark conflicts
- `conflicts[].trademark_name`: The conflicting trademark
- `conflicts[].office`: "USPTO" or "WIPO"
- `conflicts[].class`: Nice Classification class
- `conflicts[].severity`: "Critical", "High", "Medium", or "Low"
- `conflicts[].recommendation`: Recommended action

### Marketplace Data

**GET /v1/marketplace/stats**

Returns aggregated marketplace statistics for a given TLD and date range.

**Parameters:**
- `tld` (query, required): TLD extension (e.g., "com", "net", "io")
- `start_date` (query, optional): Start date (YYYY-MM-DD). Default: 90 days ago.
- `end_date` (query, optional): End date (YYYY-MM-DD). Default: today.

**Response Fields:**
- `transaction_count`: Total transactions in period
- `median_price`: Median sale price in USD
- `average_price`: Average sale price in USD
- `total_volume`: Total sales volume in USD
- `price_trend`: Percentage change from previous period

### Domain Availability

**GET /v1/availability/{domain}**

Checks whether a domain is currently registered or available for registration.

**Response Fields:**
- `domain`: The queried domain
- `available`: Boolean
- `registrar`: Current registrar (if registered)
- `expiration_date`: Expiration date (if registered)
- `estimated_registration_cost`: Estimated cost to register (if available)

## Webhooks

Premium Enterprise subscribers can configure webhooks to receive real-time notifications for domain valuation changes. Register a webhook URL in Account Settings > API > Webhooks.

**Webhook Payload:**
```json
{
  "event": "valuation_changed",
  "domain": "example.com",
  "old_valuation": 12000,
  "new_valuation": 13500,
  "change_percent": 12.5,
  "timestamp": "2026-06-28T14:30:00Z"
}
```

Webhooks are sent as HTTP POST requests with a JSON payload. The endpoint must respond with a 2xx status code within 10 seconds. Failed deliveries are retried 3 times at 5-minute intervals. Webhook logs are available in Account Settings > API > Webhook Logs.

## Error Handling

| Code | Meaning | Action |
|---|---|---|
| 400 | Bad Request | Check request format and parameters |
| 401 | Unauthorized | Verify API key is valid and active |
| 403 | Forbidden | API key lacks required permissions |
| 404 | Not Found | Domain does not exist in database |
| 429 | Too Many Requests | Wait for rate limit reset (see Retry-After header) |
| 500 | Internal Server Error | Retry request; contact support if persistent |

All error responses include a `message` field with a human-readable description and a `code` field for programmatic handling. For persistent errors, include the `request_id` from the response meta when contacting support.

## SDKs and Libraries

Official SDKs are available for Python, JavaScript/Node.js, Go, and Ruby. Install via your package manager:

- **Python:** `pip install ceche-sdk`
- **JavaScript:** `npm install @ceche/sdk`
- **Go:** `go get github.com/ceche/sdk-go`
- **Ruby:** `gem install ceche-sdk`

Community-maintained SDKs are available for PHP, Java, and C#. Community SDKs are not officially supported; report issues to the respective maintainers.

## Getting Started

1. Create a free account at [ceche.com](/)
2. Navigate to Account Settings > API Keys
3. Generate your API key
4. Review the endpoint documentation above
5. Make your first API call using the valuation endpoint

For integration assistance, schedule a call with our enterprise team through the [Contact](/resources/contact) page. Enterprise subscribers receive a complimentary 60-minute onboarding session covering API setup, authentication, and custom integration workflows.

For a complete view of Ceche resources, visit the [Resources Hub](/resources/index).
