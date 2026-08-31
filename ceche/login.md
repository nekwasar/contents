# Login

## Meta
- **Title**: Log In to Ceche | Ceche
- **Description**: Log in to your Ceche account to appraise domains, run scans, and access the marketplace. Free accounts get 12 appraisals daily.
- **Keywords**: Ceche login, sign in, domain account, member login

## Content

### Welcome Back
Log in to continue appraising, scanning, and exploring the marketplace.

### Your Account, Your Tools
Once you're in, everything you need is one click away:

- **Appraise** — the full [16-dimension engine](/appraise) with your daily budget
- **Scan** — the [domain scanner](/scan) with DA, spam, and backlink data
- **Marketplace** — browse and [buy premium domains](/marketplace)
- **API keys** — manage programmatic access from your [dashboard](/api-keys)

### Security You Can Trust
- Passwords are hashed with bcrypt (cost 12) — never stored in plaintext
- Sessions use short-lived JWTs with refresh rotation
- Domain searches are encrypted at rest with AES-256-GCM

### Don't Have an Account?
Sign up free — you get 12 appraisals per day, the name search tool, and basic WHOIS lookups with no credit card. [Create your free account](/signup).

Prefer the numbers first? [See what each plan includes](/pricing) before you commit.

## Links
- [Create a free account](/signup) — 12 appraisals daily
- [See pricing](/pricing) — compare plans
- [Appraise a domain](/tools/appraisal) — try before you log in

## Notes
- Redirect authenticated users to the dashboard automatically
- Show a "forgot password" path even if it currently routes to contact
- Trust signals (encryption, bcrypt) build confidence without clutter