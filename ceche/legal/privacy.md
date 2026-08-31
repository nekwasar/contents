# Privacy Policy

## Meta
- **Title**: Privacy Policy | Ceche
- **Description**: How Ceche collects, uses, and protects your data — including AES-256-GCM encryption of domain searches, GDPR rights, and third-party sharing practices.
- **Keywords**: Ceche privacy, privacy policy, data protection, encrypted domain data, GDPR

## Content

### 1. What We Collect

**Account data** — Email, name, and authentication credentials when you register.

**Usage data** — Appraisals run, scans executed, marketplace activity, and API calls. This powers your history and billing.

**Domain searches** — The domain names you check. These are the core asset we protect: they are encrypted at rest and never shared.

**Payment data** — Processed by our payment provider (Paystack). We do not store card numbers.

### 2. How Domain Searches Are Protected

- Every domain name in our database is encrypted at rest with AES-256-GCM
- Searches are tied to your account and visible only to you
- We do not sell or share search data — your interest in a name is your competitive edge, not our product
- A database dump leaks nothing usable

### 3. How We Use Data

- Operating the platform: appraisals, scans, reveals, and marketplace transactions
- Account management and billing
- Product improvement and fraud prevention
- Support and communication about your account

We do not sell personal data. We do not use your search history for advertising.

### 4. Sharing

- **Payment provider** — Paystack processes transactions; they receive only what's required to complete a payment
- **Email provider** — Brevo sends transactional emails (receipts, verification) on our behalf
- **Registrars** — After a reveal, handoff links send you to Dynadot, Namecheap, or Porkbun; we share no data with them
- **Legal obligations** — Where required by law, we may disclose data with notice where permitted

### 5. Retention

- Account data: until you close your account
- Transaction records: retained for financial record-keeping (7 years where required by law)
- Domain searches: encrypted, retained for your history, deleted on account closure

### 6. Your Rights (GDPR)

- Access: request a copy of your personal data
- Rectification: correct inaccurate data
- Erasure: request deletion of your data
- Portability: export your data in a structured format
- Objection: object to processing for legitimate interests

Submit requests via the [contact page](/resources/contact). We respond within 30 days.

### 7. Security

- Passwords hashed with bcrypt (cost 12), never stored in plaintext
- Sessions use short-lived JWTs with refresh rotation
- API keys hashed at rest with SHA-256
- TLS in transit for all platform traffic

### 8. Changes to This Policy

Updates are announced via the [changelog](/resources/changelog). Material changes take effect 14 days after notice.

### 9. Contact

Privacy questions: [contact the team](/resources/contact).

## Links
- [Terms of service](/legal/terms) — the agreement governing use
- [Cookie policy](/legal/cookies) — tracking technologies
- [Contact](/resources/contact) — data requests
- [Changelog](/resources/changelog) — policy updates

## Notes
- Legal review required before launch
- The encrypted-search section is a differentiator — position it prominently
- GDPR rights are listed; confirm operational support before claiming them publicly