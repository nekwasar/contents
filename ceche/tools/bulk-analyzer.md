---
title: "Bulk Domain Analyzer | Portfolio Pricing Tool | Ceche"
description: "Price up to 10,000 domains at once with Ceche Bulk Analyzer. Get valuations, priority scores, and recommended actions. Premium feature."
---
# Ceche Bulk Analyzer

## Price, Prioritize, and Audit Domain Portfolios at Scale

The Ceche Bulk Analyzer prices up to 10,000 domains in a single batch operation, returning individual valuations, priority scores, and recommended actions (sell, hold, or drop) for each domain. It is the most efficient tool for domain investors managing large portfolios, agencies conducting client portfolio audits, and investors evaluating bulk acquisition opportunities. The tool processes 5,000 domains in under 2.5 minutes and generates exportable reports in CSV format.

The Bulk Analyzer is available to Premium Startup ($79/mo) and Premium Enterprise ($129/mo) subscribers. Free account users can analyze up to 5 domains individually using the standard appraisal tool. Premium Enterprise subscribers also receive access to custom scoring weights, which allow adjustment of the 16-Dimension Framework to reflect specific investment theses.

The tool was used to price David Kwon's 2,300-domain portfolio, identifying 34 names worth more than $1,000 each and 340 names worth less than $10 — a portfolio-level analysis that would have taken 40+ hours to complete manually.

## How It Works

### Step 1: Upload Your Domain List

Upload a CSV file with one column containing your domain names. The column header should be "domain." Each row should contain a single domain name without protocol (e.g., "example.com" not "https://example.com").

**Supported Formats:** .csv, .tsv, .txt (one domain per line)
**Maximum File Size:** 5MB
**Maximum Domains:** 10,000 per batch

Invalid domain formats are skipped with an error message. The tool accepts domains across all TLDs tracked in the Ceche database (2,847 extensions). Internationalized domain names (IDNs) are supported in their ASCII-encoded form (Punycode).

### Step 2: Processing

The Bulk Analyzer evaluates each domain across all 16 dimensions of the Ceche valuation framework. Processing time scales linearly with batch size: approximately 30 seconds for 1,000 domains, 2 minutes for 5,000 domains, and 4 minutes for 10,000 domains. The tool uses parallel processing architecture to optimize throughput.

During processing, each domain is evaluated against the full Ceche dataset of 47.3 million confirmed transactions. The tool also pulls current registry pricing data from the [Domain Database](/tools/domain-database) to calculate estimated renewal costs.

### Step 3: Review Results

Results are displayed in an interactive table with sortable columns and filterable rows. You can filter by TLD, valuation range, priority score, and recommended action. The results table includes the following columns:

**Output Columns:**

| Column | Description |
|---|---|
| Domain Name | The input domain |
| Ceche Valuation | Estimated market value in USD |
| 16-Dimension Score | Raw score (0-100) from the valuation framework |
| Priority Score | Composite score (1-100) ranking domains by investment potential |
| Recommended Action | Sell, Hold, or Drop |
| Estimated Sale Time | Predicted days to sale based on market demand |
| Comparable Sales Count | Number of comparable transactions in database |
| Estimated Renewal Cost | Annual renewal fee from registry data |
| SEO Score | SEO authority score (0-100) if available |

### Step 4: Export

Export results as CSV for import into portfolio management tools, spreadsheets, or CRM systems. The CSV includes all columns displayed in the results table. Premium Enterprise subscribers can also export as JSON for programmatic integration.

## Priority Score Explained

The Priority Score (1-100) is a composite metric that ranks domains by investment potential. It weights:

- **Valuation (50%):** Higher-valued domains receive higher priority scores
- **Sale Velocity (30%):** Domains that sell faster (based on TLD, price range, and demand data) receive higher scores
- **Market Demand (30%):** Domains with stronger buyer intent signals (search volume, CPC, comparable sales activity) receive higher scores

**Priority Score Tiers:**

| Score | Interpretation | Recommended Action |
|---|---|---|
| 80-100 | Premium asset. High value, fast sale. | List immediately at Ceche valuation |
| 60-79 | Strong asset. Good value, moderate sale speed. | List at or slightly below Ceche valuation |
| 40-59 | Average asset. Moderate value, slower sale. | Hold or list at discount |
| 20-39 | Below average. Low value, slow sale. | Consider dropping or liquidating |
| 0-19 | Poor asset. Minimal value, unlikely to sell. | Drop to eliminate renewal cost |

## Recommended Actions

### Sell

The "Sell" recommendation indicates that the domain has meaningful value and active buyer demand. Domains recommended for sale typically have Priority Scores above 60, Ceche valuations above $100, and Buyer Intent Scores above 50. The recommendation includes a suggested listing price based on the Ceche valuation, comparable sales, and current market demand.

Listing options on the Ceche marketplace:
- **Standard Listing ($5):** The domain appears in standard marketplace search results
- **Priority Listing ($10):** The domain receives a 72-hour visibility boost in search results and featured sections
- **Commission:** 8-15% of final sale price (sliding scale based on transaction value)

Investor persona David Kwon listed 47 domains recommended for sale by the Bulk Analyzer. Within 60 days, he sold 23 names for a combined $41,200. The Bulk Analyzer's recommended prices were within 15% of the final sale prices for 19 of the 23 transactions.

### Hold

The "Hold" recommendation indicates that the domain has value but limited current buyer demand. Domains recommended for holding typically have Priority Scores between 40-59 and valuations between $50-$500. These domains may appreciate over time, or they may become more liquid as market conditions change.

The Hold recommendation includes an estimated appreciation forecast based on TLD trends, industry demand, and historical price movement. Domains in growing industries (AI/ML, fintech) with stable or growing valuations are better hold candidates than domains in declining industries.

### Drop

The "Drop" recommendation indicates that the domain has minimal value and should be allowed to expire to eliminate renewal costs. Domains recommended for dropping typically have Priority Scores below 20, valuations below $10, and no meaningful backlink profile or organic traffic.

The Drop recommendation includes the estimated annual renewal cost savings. In David Kwon's portfolio, dropping 340 domains recommended by the Bulk Analyzer saved $4,800 in annual renewal costs. These resources were reallocated to acquiring 12 higher-value names that generated $18,400 in sales within 90 days.

## Custom Scoring

Premium Enterprise subscribers can customize the 16-Dimension weighting to reflect their specific investment thesis. The default weights are documented in the [16-Dimension Framework](/resources/16-dimension-framework) resource.

**Common Custom Weighting Profiles:**

**SEO-Focused Buyer:**
- Increase: Backlink Profile (8% → 15%), Organic Traffic (7% → 12%), Domain Age (5% → 8%)
- Decrease: Brand Potential (7% → 3%), Emotional Resonance (5% → 2%), Social Media Availability (4% → 1%)

**Brand-Focused Buyer:**
- Increase: Brand Potential (7% → 15%), Pronounceability (7% → 12%), Semantic Clarity (8% → 12%)
- Decrease: Backlink Profile (8% → 3%), Organic Traffic (7% → 2%), Domain Age (5% → 2%)

**Value Investor:**
- Increase: Comparable Sales (8% → 15%), Buyer Intent (6% → 12%), Industry Trend (5% → 10%)
- Decrease: Brand Potential (7% → 3%), Emotional Resonance (5% → 2%), Social Media Availability (4% → 2%)

Custom weights are saved per account and applied to all Bulk Analyzer and API valuations. To configure custom weights, go to Account Settings > Valuation > Custom Weights.

## Case Study: Portfolio Optimization

Domain investor David Kwon used the Bulk Analyzer to optimize his 2,300-domain portfolio:

**Input:** 2,300 domains in CSV format
**Processing Time:** 2 minutes 28 seconds
**Output:**
- 89 domains valued above $1,000 (total estimated value: $347,000)
- 340 domains valued between $100-$999 (total estimated value: $89,400)
- 1,871 domains valued below $100 (total estimated value: $41,200)
- 340 domains valued below $10 (total estimated value: $680)

**Actions Taken:**
- Listed 47 high-priority domains on Ceche marketplace → sold 23 for $41,200
- Dropped 340 low-value domains → saved $4,800/year in renewals
- Held 120 moderate-value domains → monitoring for appreciation

**Net Result:** $46,000 improvement in portfolio economics within 60 days

## Comparing Bulk Analyzer to Competitor Tools

**GoDaddy:** GoDaddy offers bulk appraisal through its domain brokerage tools, but the output is a single estimated value per domain with no dimension breakdown, no priority scoring, and no recommended actions. Ceche's Bulk Analyzer provides 16-dimension data, priority ranking, and actionable recommendations.

**EstiBot:** EstiBot offers bulk valuation through its API, but the accuracy rate (58.9% within 20% margin) is significantly lower than Ceche (84.7%). EstiBot also does not provide priority scoring, renewal cost analysis, or marketplace integration.

**Sedo:** Sedo provides portfolio management tools for listed domains, but these tools only work for domains listed on Sedo. Ceche's Bulk Analyzer works on any domain, regardless of where it is registered or listed.

## Getting Started

1. Subscribe to Premium Startup ($79/mo) or Premium Enterprise ($129/mo)
2. Navigate to Tools > Bulk Analyzer
3. Prepare a CSV file with your domain list
4. Upload the file and wait for processing (2-4 minutes for typical batches)
5. Review results, filter by priority score, and take action

For enterprise bulk analysis (10,000+ domains), contact us through the [Contact](/resources/contact) page for custom processing arrangements.

For a complete view of Ceche tools, visit the [Resources Hub](/resources/index).
