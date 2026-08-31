# Domain Appraisal

## Route
`/tools/appraisal` (public) / `/appraise` (app subdomain)

## Purpose
16-dimension domain appraisal engine. Rate-limited (3/day unsigned, 12/day signed up).

## Target Audience
Domain investors, startup founders, anyone evaluating a domain name.

## Key Features
- 16-dimension scoring engine
- TLD authority, length, pronounceability, brandability
- Trademark risk check (USPTO/WIPO)
- Historical DNS & spam record
- Estimated value range with confidence score
- Free tier: 3 modules, Premium: full breakdown

## Related Pages
- `/appraisal-limit` (rate limit error page)
- `/pricing` (upgrade for more appraisals)
- `/search` (search then appraise)

## Current Status
Built — appraise/page.tsx (497 lines). Full appraisal form with padlock overlay for premium content.

## Content Needs
- Appraisal result explanations
- Module descriptions
- Upgrade prompts
- Value range interpretations
