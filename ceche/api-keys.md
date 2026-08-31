# API Keys

## Meta
- **Title**: API Keys — Manage Programmatic Access | Ceche
- **Description**: Create, rotate, and revoke Ceche API keys for programmatic domain intelligence. Enterprise tier includes full API access with generous rate limits.
- **Keywords**: API keys, Ceche API, developer access, domain intelligence API, API management

## Content

### Programmatic Domain Intelligence
Ceche's API gives developers and power users direct access to the same appraisal, search, and intelligence data the platform runs on. API keys are how you authenticate — create one per project, rotate them regularly, and revoke anything you don't use.

### Managing Your Keys

**Create a key** — One click, scoped to the permissions you choose (appraise, scan, reveal). Each key gets a name so you can track what it's used for.

**Rotate keys** — If a key leaks or a project changes hands, delete it and issue a fresh one. Old keys stop working immediately.

**Rate limits by tier** — Free and Startup plans have daily API budgets; Premium Enterprise gets the generous limits built for production workloads. See [pricing](/pricing) for exact numbers.

### Authentication
Send your key as a Bearer token:

```
Authorization: Bearer your_api_key_here
```

Keys are hashed at rest with SHA-256 — we never store the raw key, so a database dump leaks nothing usable. Full request/response examples live in the [API documentation](/tools/api).

### When API Access Pays Off
- **Bulk valuation** — appraise 100+ names per minute for portfolio triage
- **Availability monitoring** — poll names you're tracking and get alerted when they drop
- **Marketplace automation** — surface new blind listings matching your criteria
- **Internal tooling** — wire Ceche data into your own dashboards and reports

### Security Practices
- Never share keys in client-side code or public repos
- Use separate keys per environment (dev, staging, prod)
- Review your key list monthly and revoke unused entries

## Links
- [API documentation](/tools/api) — endpoints, examples, auth guide
- [See pricing](/pricing) — rate limits per tier
- [Appraise a domain](/appraise) — test the data before you build on it

## Notes
- Key list view: name, prefix preview, created date, last used, active toggle
- Deletion should be immediate and irreversible (with confirm step)
- Rate-limit meter per key is a strong enterprise signal