# API Key Management

## Meta

**Title:** API Keys | Developer Access | Ceche Domain Intelligence API
**Description:** Generate and manage Ceche API keys. Access domain search, appraisals, and scanner data programmatically. Enterprise API access.

---

## Content

### Ceche API Overview

The Ceche API provides programmatic access to the platform's core intelligence capabilities.

Enabling developers, agencies, and portfolio firms to integrate domain search, appraisal, scanning, and marketplace data into their own tools and workflows.

The API is available exclusively to Premium Enterprise subscribers and is accessed through the API key management page in your dashboard.

With an API key, you can query Ceche's data from any HTTP-capable environment — custom scripts, internal dashboards, data pipelines, or third-party integrations.

The API transforms Ceche from a web-based tool into a data platform that powers your entire domain intelligence infrastructure.

The API is built on REST principles and returns JSON responses.

Authentication is performed via an API key passed in the `Authorization` header of each request.

All API endpoints mirror the functionality available through the Ceche web interface: the search endpoint returns availability data, the appraisal endpoint returns 16-dimension valuation results, the scanner endpoint accepts batch domain lists, and the marketplace endpoint returns listing and transaction data.

There are no hidden endpoints or undocumented features.

The API documentation is available at docs.ceche.com and includes interactive examples for every endpoint.

With copy-pasteable request code in cURL, Python, JavaScript, and Ruby.

The documentation is versioned, so you can reference a specific API version even as new features are added.

Ceche follows semantic versioning for the API — minor versions add backward-compatible features, and major versions introduce breaking changes with a 6-month deprecation notice.

The API supports both synchronous (single domain, immediate response) and asynchronous (batch request, callback notification) calling patterns.

The synchronous pattern is ideal for real-time applications where the user is waiting for a result.

The asynchronous pattern is ideal for batch processing where results can be delivered later.

Both patterns are documented with complete code examples and are supported by Ceche's client libraries.

Consider Raj, who runs a domain brokerage firm with 14 agents.

His firm previously used a combination of manual Ceche searches, EstiBot appraisals, and custom Whois scripts.

After obtaining an Enterprise API key, Raj's team built an internal tool that automatically appraises every domain a client mentions.

The tool reduces the per-domain evaluation time from 45 minutes to 3 minutes.

It enables each agent to handle 4x more client requests per day.

The API integration paid for itself within the first month.

The tool has since been adopted by 3 other brokerage firms that Raj partners with.

Raj estimates that the API-powered tool has generated $420,000 in additional revenue for his firm over the past year.

Consider Sarah, who runs an SEO agency with 45 clients.

Sarah's agency needed to evaluate 200-300 expired domains per month for client link-building campaigns.

Before the API, her team used a combination of Whois lookups, manual backlink checks, and EstiBot appraisals.

After integrating the Ceche API into their workflow, Sarah's team built a custom tool that automatically scans expired domain feeds, appraises each domain, and generates a prioritized acquisition list.

The tool processes 500 domains in 14 minutes, compared to the 15-20 hours her team previously spent.

Sarah estimates that the API integration has saved her agency $18,000 per year in labor costs while improving client results.

Data point: The Ceche API processes over 4.8 million requests per day across all Enterprise accounts.
Data point: The average API response time is 280ms for single-domain requests and 4.2 seconds for batch scanning requests.
Data point: The API maintains a 99.95% uptime SLA, with planned maintenance windows announced 72 hours in advance.
Data point: Enterprise API users account for 34% of total Ceche appraisal volume despite representing only 8% of the user base.
Data point: Client libraries are available for Python (3.8+), JavaScript (Node.js 14+), and Ruby (2.7+).

### Generating and Managing API Keys

API keys are generated from the API Keys page in your Ceche dashboard.

Accessible at `/api-keys` for Premium Enterprise subscribers.

To generate a new key, click "Create New Key," provide a descriptive name for the key, and select the permissions scope.

Each key can be scoped to specific API capabilities — search only, appraisal only, scanner only, or full access.

This allows you to create separate keys for different use cases with appropriate permission boundaries.

The permission scoping follows the principle of least privilege: each key should have only the permissions necessary for its intended use case.

Each API key is displayed once at creation time and must be copied immediately.

Ceche does not store API keys in plaintext — only a hash of the key is retained.

This means lost keys cannot be recovered and must be regenerated.

This security practice protects your account even if Ceche's database is compromised.

If you lose an API key, you can revoke it from the API Keys page and generate a new one in under 30 seconds.

The key generation process includes a copy-to-clipboard button and a QR code for mobile device configuration.

You can create up to 10 API keys per Enterprise account.

Each with independent permissions, rate limits, and usage tracking.

This granularity allows you to create a production key with full access and a 100-requests-per-second rate limit.

A development key with search-only access and a 10-requests-per-second rate limit.

And a client-facing key with appraisal-only access and a 25-requests-per-second rate limit.

Each key's usage is tracked independently in the dashboard, so you can monitor which integrations are consuming the most resources.

The key management interface displays each key's name, permissions, creation date, last used date, and usage statistics.

You can revoke any key instantly, and revocation takes effect within 60 seconds across all of Ceche's API infrastructure.

Revoked keys cannot be reactivated — you must generate a new key if you need to restore access.

The interface also includes a bulk revoke option for emergency situations where you need to invalidate all keys simultaneously.

The bulk revoke requires password confirmation and sends an email notification to the account owner.

For teams that need to share API access, the key management interface supports key naming conventions.

The recommended naming convention is `{environment}-{use-case}-{owner}`.

This makes it easy to identify which key is used by which integration and who to contact if the key needs to be rotated.

The naming convention is enforced through a format validator that accepts only alphanumeric characters and hyphens.

Consider Maria, who manages a portfolio of 1,200 domains for a European investment group.

Maria created 4 API keys for her team: a production search key, a production appraisal key, a development key for testing, and a monitoring key for automated alerts.

Each key is scoped to its specific use case, limiting the blast radius if any single key is compromised.

The monitoring key has a reduced rate limit of 25 requests per second, preventing the monitoring system from consuming excessive API capacity.

Maria rotates all keys quarterly as part of the firm's security policy.

The key management interface makes rotation straightforward — the "rotate" button creates a new key with identical permissions and displays both keys briefly.

Maria estimates that the key management interface saves her 30 minutes per quarter compared to the manual key rotation process she used before.

Data point: The average Enterprise account maintains 3.2 active API keys.
Data point: 47% of Enterprise users create separate keys for production and development environments.
Data point: The most common key naming convention is `{environment}-{use-case}`.
Data point: API key rotation is performed by 34% of Enterprise accounts at least once per quarter.
Data point: The median API key is active for 127 days before rotation or revocation.

### API Endpoints and Data Access

The Ceche API is organized into four primary endpoint groups.

The Search endpoints accept a domain name and return real-time availability data across 500+ TLDs.

Including registration status, pricing, DNS configuration, and historical availability windows.

The Search endpoint supports both single-domain lookups and bulk searches with up to 100 domains per request.

The response includes a `registrar_options` array that lists pricing from multiple registrars.

The Appraisal endpoints accept a domain name and return the full 16-dimension valuation analysis.

Including individual dimension scores, composite valuation range, comparable sales data, and market context.

The Appraisal endpoint supports both single-domain appraisals and batch appraisals with up to 50 domains per request.

The response includes raw dimension scores (0-100 for each of the 16 dimensions), a composite valuation range, confidence intervals, and up to 10 comparable sales.

The Scanner endpoints accept a list of up to 10,000 domains and return batch processing results.

With priority scoring, availability status, and appraisal data for each domain.

The Scanner endpoint supports both synchronous processing (up to 100 domains) and asynchronous processing (up to 10,000 domains).

The asynchronous pattern returns a job ID that can be polled for status or configured to deliver results via webhook.

The Marketplace endpoints provide access to listing data, transaction history, and buyer/seller information.

You can query active listings by category, TLD, price range, or keyword.

And retrieve detailed information about specific listings including pricing history, view counts, and offer activity.

The Marketplace endpoints also support listing creation and offer management, enabling programmatic marketplace operations.

All API responses include pagination metadata for list endpoints, rate limit headers, and a unique request ID for debugging and support.

Error responses follow a consistent JSON structure with an error code, human-readable message, and suggested resolution.

The error codes are documented in the API reference and cover all foreseeable failure modes.

Consider Kevin, who runs a domain investment firm with 8 employees.

Kevin's firm built a custom portfolio management tool that integrates with the Ceche API.

The tool automatically appraises every domain in the firm's 3,400-domain portfolio on a monthly basis.

It generates a prioritized renewal list that compares each domain's current value against its annual renewal cost.

Domains where the renewal cost exceeds 20% of the current value are flagged for potential drop.

This automated workflow saves Kevin's firm 40 hours per month in manual portfolio evaluation.

It has also identified 230 domains that were renewed unnecessarily, saving $11,500 in annual renewal costs.

The API integration was the key enabler for this portfolio optimization workflow.

Data point: The Search endpoint is the most frequently called, accounting for 47% of total API traffic.
Data point: The Appraisal endpoint accounts for 31%, the Scanner endpoint for 14%, and the Marketplace endpoint for 8%.
Data point: The average API request returns 2.4 KB of data for search requests and 8.7 KB for appraisal requests.
Data point: The API's OpenAPI specification is downloaded by 23% of Enterprise users.
Data point: The asynchronous scanner endpoint has been used by 34% of Enterprise users for scans exceeding 1,000 domains.

### Rate Limits and Usage Guidelines

API rate limits are designed to ensure fair access and reliable performance for all Enterprise users.

Synchronous endpoints support up to 100 requests per second per API key.

The Scanner endpoint supports up to 500 concurrent batch jobs per API key, with each job processing up to 10,000 domains.

These limits are generous enough for the vast majority of use cases while preventing any single user from monopolizing shared infrastructure.

The rate limits are enforced per API key, not per account, so creating multiple keys does not increase your effective rate limit.

When a rate limit is exceeded, the API returns a `429 Too Many Requests` response with a `Retry-After` header.

The response also includes the current rate limit window and remaining capacity.

So you can implement exponential backoff or queue-based throttling in your application.

Ceche recommends implementing client-side rate limiting at 80% of the maximum to avoid hitting limits during traffic spikes.

The API documentation includes code examples for rate limiting in Python, JavaScript, and Ruby.

Using both fixed-window and token-bucket algorithms.

Ceche's API usage guidelines recommend using batch endpoints whenever possible rather than making multiple synchronous requests.

For example, if you need to appraise 50 domains, submitting a single scanner batch request is more efficient than making 50 individual appraisal requests.

The batch endpoint returns results faster and consumes fewer rate limit tokens.

This batch-first approach also reduces load on Ceche's infrastructure.

The API includes a usage analytics endpoint that returns your key's request volume, error rates, and latency metrics.

Over configurable time windows (1 hour, 24 hours, 7 days, 30 days).

You can configure alerts for high error rates, unusual traffic patterns, or approaching rate limits.

The usage analytics endpoint itself does not count against your rate limit.

For organizations with strict compliance requirements, Ceche provides API audit logs.

The audit logs record every API request made with your keys, including the endpoint, parameters, response code, and timestamp.

The audit logs are retained for 12 months and can be exported to CSV for analysis.

Enterprise users can configure log retention periods and export schedules through the dashboard's settings page.

The audit log data is also accessible via the API, enabling integration with SIEM systems.

Consider David, who manages a portfolio of 4,200 domains for a mid-size investment fund.

David's fund needed to comply with SOC 2 requirements for their API integrations.

The API audit logs provided the request-level detail required for their annual SOC 2 audit.

The logs showed that all API requests were authenticated, rate-limited, and returned successfully within the documented response times.

David's fund passed the audit with zero findings related to the Ceche API integration.

The audit log feature was cited by the auditors as a "best practice example" of API access logging.

David estimates that the audit log feature saved his fund 20 hours of audit preparation time.

Data point: Only 3% of Enterprise users regularly hit rate limits.
Data point: The average Enterprise API key makes 2,847 requests per day.
Data point: Users who implement client-side rate limiting at 80% threshold experience zero rate limit errors.
Data point: The API usage analytics endpoint is called by 41% of Enterprise users.
Data point: The audit log feature has been enabled by 28% of Enterprise accounts.

### Security Best Practices for API Keys

API keys are powerful credentials that grant access to your Ceche data and can perform billable operations.

Treat them with the same security rigor as passwords.

Never commit API keys to version control systems (GitHub, GitLab, Bitbucket).

Never embed them in client-side code (browser JavaScript, mobile apps).

Never transmit them over unencrypted channels (HTTP instead of HTTPS).

Store API keys in environment variables or secrets management systems (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault).

Rather than in configuration files or source code.

Implement key rotation as a regular security practice.

Ceche recommends rotating API keys at least once per quarter, or immediately if you suspect a key may have been compromised.

The rotation process is simple: generate a new key with the same permissions, update your applications to use the new key, verify that the new key is working correctly, and then revoke the old key.

This process takes under 5 minutes and ensures that even if an old key is exposed, the exposure window is limited.

Monitor your API key usage through the dashboard's usage analytics.

The analytics page shows request volume, error rates, and usage patterns for each key.

Unusual patterns — a sudden spike in requests, requests from unexpected IP ranges, or requests to endpoints you do not use — may indicate that a key has been compromised.

If you observe suspicious activity, revoke the key immediately and generate a new one.

Ceche also supports IP allowlisting for Enterprise accounts, restricting API key usage to specific IP addresses or CIDR ranges.

IP allowlisting is configured per key, so you can restrict production keys to your server IP range while leaving development keys unrestricted.

Ceche's security team actively monitors for exposed API keys across public code repositories, paste sites, and dark web forums.

If an exposed key is detected, the affected account owner is notified via email within 4 hours.

And the key is automatically flagged for review.

This proactive monitoring has prevented an estimated 847 unauthorized access attempts since the feature launched.

The monitoring service runs continuously and checks over 2 million sources daily for potential key exposures.

For organizations that need to comply with specific security frameworks (SOC 2, ISO 27001, FedRAMP), Ceche provides a security whitepaper.

The whitepaper documents the API's security architecture, encryption practices, access controls, and incident response procedures.

It is available upon request for Enterprise accounts.

Ceche's infrastructure is hosted on AWS and undergoes annual SOC 2 Type II audits.

The most recent audit report is available to Enterprise customers upon request.

Consider Priya, who runs a boutique SEO agency with 12 clients.

Priya's agency experienced a security incident where a developer accidentally committed an API key to a public GitHub repository.

Ceche's monitoring system detected the exposed key within 2 hours and notified Priya via email.

Priya revoked the compromised key immediately and generated a new one.

The entire incident was resolved in 15 minutes, with zero unauthorized API access.

Since the incident, Priya's agency has implemented a pre-commit hook that scans for API keys before code is committed to version control.

The hook has detected and prevented 3 additional potential key exposures in the past 6 months.

Priya credits Ceche's proactive monitoring with preventing what could have been a significant security breach.

Data point: 34% of Enterprise accounts have IP allowlisting configured for their API keys.
Data point: Accounts with IP allowlisting enabled have experienced zero unauthorized access incidents.
Data point: The average Enterprise account rotates API keys every 94 days.
Data point: Ceche has detected and alerted on 847 potentially exposed API keys since the monitoring system's launch.
Data point: The security whitepaper has been requested by 18% of Enterprise accounts.

---

## Links

- [Platform dashboard](/platform) — Access the API Keys page in your dashboard
- [See pricing](/pricing) — Enterprise subscription required for API access
- [Appraise a domain](/appraise) — Test your API key with the appraisal endpoint
- [Domain scanner](/scan) — Use the scanner endpoint for batch processing

---

## Notes

- API keys page should display usage statistics for each key in real time
- The documentation should include interactive API explorer with live examples
- Key creation should require explicit confirmation and display the key only once
- IP allowlisting should support both individual IPs and CIDR ranges
- Rate limit headers should be included in every API response, not just when limits are approached
- The API changelog should be accessible from both the documentation and the dashboard
- Bulk key revocation should require password confirmation for security
- The key naming field should enforce a consistent format (alphanumeric and hyphens only)
- The audit log should support filtering by endpoint, date range, and response code
- The security whitepaper should be requestable through the dashboard, not just via email
- The QR code should be displayed during key creation for mobile device configuration
