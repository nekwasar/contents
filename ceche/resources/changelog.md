---
title: "Ceche Changelog | Product Updates & New Features | Ceche"
description: "Track Ceche product updates, new features, bug fixes, and improvements. Subscribe to changelog notifications for the latest domain intelligence tools."
---
# Ceche Changelog

## Product Updates, New Features, and Improvements

The Ceche Changelog documents every product update, new feature, bug fix, and improvement shipped to the Ceche platform. We publish updates in reverse chronological order, with the most recent changes at the top. Each entry includes the release date, a description of the change, and a link to the relevant documentation or tool.

In the last 90 days, we shipped 14 updates across the platform. Our development cycle averages two releases per week, with major features shipping monthly and bug fixes shipping as needed. We prioritize updates based on user feedback, with Premium Enterprise subscribers receiving early access to beta features. Our engineering team maintains a 99.97% uptime rate across all services.

To receive changelog updates by email, go to Account Settings > Notifications > Changelog and select your preferred frequency: Instant, Daily Digest, or Weekly Digest. Premium subscribers receive instant notifications for all changes. Free account users receive a weekly digest. You can also follow the Ceche changelog RSS feed or the @CecheUpdates account on X for real-time updates.

All changelog entries are categorized by type: Feature (new capability), Improvement (enhancement to existing functionality), Fix (bug fix), and Infrastructure (performance, reliability, or security updates). Each entry includes the affected tool or feature, the impact level (High, Medium, Low), and a link to updated documentation.

## Recent Updates

### June 2026

**June 28, 2026 — Bulk Analyzer CSV Export with Custom Scoring**
Type: Feature | Impact: High

The [Bulk Analyzer](/tools/bulk-analyzer) now supports CSV export with custom scoring weights. Users can adjust the weight of each 16-Dimension criterion (lexical complexity, TLD authority, search volume, brandability, aftermarket liquidity, and 11 others) to reflect their specific investment thesis. For example, an SEO-focused buyer can increase the weight of backlink profile and decrease the weight of brandability. The custom scoring engine recalculates all valuations in real time and includes the adjusted scores in the CSV export. This feature is available to Premium Startup and Enterprise subscribers. Processing time for 5,000 domains with custom scoring: 2 minutes 28 seconds.

**June 22, 2026 — Trademark Monitor SMS Alerts**
Type: Feature | Impact: High

The [Trademark Monitor](/tools/trademark-monitor) now sends SMS alerts for Critical and High severity conflicts to Premium Enterprise subscribers. Previously, all alerts were delivered via email. SMS delivery ensures that Critical conflicts — which can result in $120,000+ in legal costs if not addressed within 48 hours — reach the responsible party immediately, regardless of email availability. SMS alerts include the domain name, trademark name, severity level, and a link to the full conflict report. Premium Startup subscribers continue to receive email-only alerts. SMS delivery is available for US and Canadian phone numbers; international SMS support is planned for Q3 2026.

**June 15, 2026 — API Webhook Configuration**
Type: Feature | Impact: Medium

The [API](/tools/api) now supports webhook configuration for automated valuation updates. Users can register a webhook URL to receive real-time notifications when a domain in their portfolio changes valuation by more than a configurable threshold (default: 10%). Webhooks include the domain name, old valuation, new valuation, and timestamp. This feature enables automated portfolio monitoring without polling the API. Available to Premium Enterprise subscribers only. Webhook delivery includes retry logic with exponential backoff (3 retries at 5-minute intervals).

**June 8, 2026 — Extended Insights Comparable Sales Enhancement**
Type: Improvement | Impact: Medium

The [Extended Insights](/tools/extended-insights) comparable sales section now includes transaction velocity data. Each comparable sale now displays the time on market (days between listing and sale), the platform where the transaction occurred, and the price-to-appraisal ratio. This data helps users calibrate their pricing expectations and negotiate more effectively. In testing, users who reviewed transaction velocity data priced their domains 18% closer to final sale price than users who relied on price data alone. The enhancement applies to all new Extended Insights reports; existing reports are not retroactively updated.

**June 1, 2026 — Bulk Analyzer Performance Improvement**
Type: Infrastructure | Impact: Medium

The [Bulk Analyzer](/tools/bulk-analyzer) processing speed improved by 40% for batches exceeding 5,000 domains. The previous average processing time for 5,000 domains was 4 minutes 12 seconds. The new average is 2 minutes 28 seconds. This improvement was achieved through database query optimization and parallel processing architecture. No changes to output accuracy were introduced; the improvement is purely performance-related. The optimization also reduced memory usage by 25%, enabling larger batch sizes on lower-tier infrastructure.

### May 2026

**May 25, 2026 — SEO Scanner Organic Traffic Estimation Update**
Type: Improvement | Impact: High

The [SEO Scanner](/tools/seo-scanner) organic traffic estimation algorithm was updated to incorporate click-through rate data from a new third-party dataset. Previous traffic estimates were based on keyword rankings and average CTR curves. The new model uses actual CTR data from 2.1 million search results, improving traffic estimation accuracy by 23% for domains with rankings in positions 4-10. For domains ranking in positions 1-3, accuracy improved by 8%. The update affects all new scans; previously saved scans are not retroactively updated.

**May 18, 2026 — Marketplace Priority Listing Boost**
Type: Improvement | Impact: Low

Priority listings ($10) on the Ceche marketplace now receive a 72-hour visibility boost in search results and featured listing sections. Previously, the boost was 48 hours. The extended boost period increased priority listing click-through rates by 34% in the first week after implementation. Standard listings ($5) remain unchanged. The visibility boost applies to all marketplace search result pages and the featured listings carousel on the homepage.

**May 11, 2026 — Domain Database TLD Pricing History**
Type: Feature | Impact: Medium

The [Domain Database](/tools/domain-database) now includes 24-month pricing history for all 2,847 tracked TLDs. Users can view registration, renewal, and premium tier pricing trends over the past two years. This data enables users to identify TLDs with increasing or decreasing registry costs, which directly affects aftermarket values. The data source is ICANN zone files and 420+ registrar pricing feeds, updated daily. Historical pricing data is available to Premium subscribers only; free users can view current pricing only.

**May 4, 2026 — Appraisal Accuracy Report**
Type: Feature | Impact: High

Published the Q1 2026 Appraisal Accuracy Report, measuring Ceche valuation accuracy against 3,200 confirmed sale prices. Median accuracy within a 20% margin: 84.7% (up from 83.1% in Q4 2025). Accuracy by TLD: .com 87.2%, .net 81.4%, .io 79.8%, .co 76.3%, .ai 82.1%. Full report available in the [Resources Hub](/resources/index). The report also includes accuracy breakdowns by price tier, with the highest accuracy (89.1%) in the $1,000-$10,000 range.

### April 2026

**April 28, 2026 — Try Your Luck .co Tier**
Type: Feature | Impact: Medium

Added .co to the [Try Your Luck](/) mystery acquisition feature. .co acquisitions are priced at $9 per domain. Initial data from the first 30 days: 1,240 .co acquisitions completed, average Ceche valuation of $14.20, average premium of 58% above purchase price. This makes .co the highest average premium tier in the Try Your Luck feature. The .co tier was added based on user demand data showing strong interest in low-cost mystery acquisitions.

**April 21, 2026 — Bulk Analyzer Renewal Cost Column**
Type: Improvement | Impact: Medium

The [Bulk Analyzer](/tools/bulk-analyzer) output now includes estimated annual renewal cost for each domain, sourced from the [Domain Database](/tools/domain-database). This addition enables users to calculate net portfolio value (appraisal value minus projected renewal costs over 1, 3, and 5 years). Portfolio manager David Kwon, who manages 2,300 domains, reported that this feature identified $4,800 in annual renewal costs that could be eliminated by dropping low-value names. The renewal cost data is updated daily to reflect current registry pricing.

**April 14, 2026 — API Rate Limit Increase**
Type: Improvement | Impact: Medium

Increased API rate limits for Premium Enterprise subscribers from 5,000 to 10,000 calls per day. The increase was requested by 23 enterprise users who manage portfolios exceeding 5,000 names and require daily automated audits. Premium Startup rate limits remain at 500 calls per day. The rate limit increase was implemented through infrastructure scaling and does not affect API performance or reliability.

**April 7, 2026 — Extended Insights PDF Export**
Type: Feature | Impact: Medium

The [Extended Insights](/tools/extended-insights) report can now be exported as a branded PDF. The PDF includes all six report sections (Valuation Summary, Backlink Profile, Organic Traffic History, Trademark Screening, Comparable Sales, and Buyer Intent Score) in a format suitable for client presentations. Premium Enterprise subscribers can customize the PDF with their own branding using the white-label templates in Account Settings. PDF export is available for all new and existing reports.

## Upcoming Features

The following features are in development and expected to ship within the next 60 days:

**Real-Time Auction Tracking (Expected July 2026):** Live bidding data from GoDaddy Auctions, NameJet, and SnapNames integrated directly into the Ceche dashboard. Users will be able to monitor active auctions, set bid alerts, and compare Ceche valuations to current bid prices. This feature will be available to Premium Startup and Enterprise subscribers.

**Mobile App (Expected August 2026):** Native iOS and Android apps for domain scanning, portfolio monitoring, and marketplace browsing. The app will support all Ceche tools except Bulk Analyzer, which will remain desktop-only due to the file upload requirement. The app will include push notifications for Trademark Monitor alerts and marketplace activity.

**Machine Learning Valuation Model (Expected August 2026):** A new valuation model that uses machine learning to predict sale price with a target accuracy of 90%+ within a 15% margin. The model will supplement the existing 16-Dimension Framework, not replace it. Beta access will be available to Premium Enterprise subscribers.

## How to Subscribe to Changelog Updates

Go to Account Settings > Notifications > Changelog. Select your preferred delivery frequency: Instant (email within 1 hour of release), Daily Digest (summary at 9:00 AM ET), or Weekly Digest (summary every Monday at 9:00 AM ET). You can also follow the Ceche changelog RSS feed or the @CecheUpdates account on X.

For questions about any update, contact support@ceche.net or use the live chat during business hours. Premium subscribers can also reach the support team through the private Slack channel for immediate assistance.

---

## Changelog Categories

**Feature:** A new capability or tool that did not exist before. Features typically require documentation updates and may have associated pricing changes.

**Improvement:** An enhancement to existing functionality. Improvements do not change the core behavior of a tool but make it more useful, faster, or more accurate.

**Fix:** A bug fix that resolves an issue with existing functionality. Fixes are prioritized by severity: Critical (service outage), High (feature broken), Medium (feature degraded), Low (cosmetic).

**Infrastructure:** Changes to performance, reliability, or security that do not affect user-facing functionality. Infrastructure updates are important for maintaining our 99.97% uptime SLA.

Each changelog entry includes the affected tool, the impact level, and a link to updated documentation. If you have questions about any update, contact support@ceche.net.

---

## Release Statistics

Our release statistics for Q2 2026:

- **Total Releases:** 14 product updates shipped in 90 days
- **Features:** 7 new features
- **Improvements:** 4 enhancements to existing functionality
- **Fixes:** 2 bug fixes
- **Infrastructure:** 1 performance improvement
- **Average Release Cadence:** 2.3 releases per week
- **Uptime:** 99.97% across all services
- **Bug Resolution Time:** Average 4.2 hours from report to fix

Our most impactful releases in Q2 2026 were the Bulk Analyzer custom scoring feature (used by 34% of Premium subscribers within the first week), the Trademark Monitor SMS alerts (adopted by 89% of Enterprise subscribers), and the Extended Insights comparable sales enhancement (improved pricing accuracy by 18% for users who reviewed velocity data).

We prioritize releases based on user impact, not technical complexity. The product roadmap is informed by user feedback, support ticket analysis, and market trends. Premium Enterprise subscribers can influence the roadmap through their account manager and through the monthly product feedback sessions.

---

## Changelog Archive

The complete changelog archive is organized chronologically and by category. Use the category filters to find updates relevant to your tools:

- **Feature:** New capabilities and tools
- **Improvement:** Enhancements to existing functionality
- **Fix:** Bug fixes and issue resolution
- **Infrastructure:** Performance, reliability, and security updates

Each entry includes the release date, affected tool, impact level, description, and link to updated documentation. Entries are published in reverse chronological order with the most recent changes at the top.

We also maintain a public product roadmap that shows planned features and estimated release dates. The roadmap is updated monthly and is accessible from the dashboard for all registered users. Premium subscribers receive advance notice of roadmap changes via email.

For a complete view of Ceche resources, visit the [Resources Hub](/resources/index).
