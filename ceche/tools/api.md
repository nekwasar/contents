# API Access

## Meta
- **Title**: Ceche API — Programmatic Domain Intelligence
- **Description**: Build on Ceche's domain intelligence API: appraisals, availability checks, and marketplace data. Bearer token auth, versioned endpoints, Enterprise rate limits.
- **Keywords**: domain API, domain intelligence API, appraisal API, domain valuation API, Ceche API, REST API domains

## Content

### Domain Intelligence, Programmatically
The Ceche API exposes the same appraisal, search, and intelligence data the platform runs on — as versioned REST endpoints with token auth and per-tier rate limits.

### Getting Started

**Step 1 — Get a key**
Create an API key from your [dashboard](/api-keys). Keys are scoped to permissions (appraise, scan, reveal) and hashed at rest with SHA-256 — we never store the raw key.

**Step 2 — Authenticate**
Send your key as a Bearer token on every request:

```
Authorization: Bearer your_api_key_here
```

**Step 3 — Make your first call**
```
POST /api/v1/appraise
{ "domain": "example.com" }
```

Full request and response examples for every endpoint live in the API reference below.

### What You Can Build

**Bulk valuation** — Appraise hundreds of names per minute for portfolio triage. The same engine that powers the [web appraiser](/appraise).

**Availability monitoring** — Poll names you're tracking and act the moment they drop. Same live DNS checks as the [scanner](/scan).

**Marketplace automation** — Surface new blind listings matching your criteria. Integrate with the [marketplace](/marketplace) data.

**Internal tooling** — Wire Ceche intelligence into your own dashboards, reports, and client deliverables.

### Rate Limits by Tier

| Plan | Daily Appraisal Capacity |
|------|------------------------|
| Free | Triage-level limits |
| Premium Startup | Moderate production use |
| Premium Enterprise | Generous limits for production workloads |

See exact numbers on the [pricing page](/pricing).

### Versioning and Stability
- Endpoints are versioned under `/api/v1/` — v2 lands without breaking v1
- Deprecation headers announce removals one release ahead
- All endpoints return consistent JSON error shapes

### Security Notes
- Never expose keys in client-side code or public repos
- Use separate keys per environment (dev, staging, prod)
- Rotate keys from the [API keys page](/api-keys) if one leaks

## Links
- [Manage API keys](/api-keys) — create and rotate keys
- [Pricing](/pricing) — rate limits per tier
- [Appraise a domain](/appraise) — test the data first
- [Help center](/resources/help-center) — API FAQs

## Notes
- Include a code-block-heavy reference layout — developers scan for examples
- Auth section must show the exact header format
- Rate-limit tables must match the live tier config