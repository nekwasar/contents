# How Unmasking Works

## Meta
- **Title**: How Domain Unmasking Works — Blind Listings, Reveals, Locks | Ceche
- **Description**: Understand Ceche's pay-to-reveal mechanics: blind listings with hidden names, reveal fees, 5-minute domain locks, and anti-sniping protection. Explained step by step.
- **Keywords**: domain unmasking, blind listing, pay to reveal domain, domain lock, anti-sniping domain

## Content

### Why Names Are Hidden
Public marketplaces get scraped. The moment a premium name appears, bots and flippers register or bid it up. Ceche hides the name and shows the intelligence instead — so value, not visibility, drives the transaction.

### The Blind Listing Model

**What buyers see**
Every listing shows the full picture: estimated value, health score, CPC, keyword intent, brandability, TLD, category. Everything except the name.

**What buyers don't see**
No hints. No asterisk reveals, no partial characters, no "starts with a C" clues. The name is a black box until a reveal happens.

### The Reveal Flow

**Step 1 — Evaluate the stats**
Compare the intelligence against what you'd pay to see the name. Reveal fees scale with value: $5 to $50.

**Step 2 — Pay to reveal**
Payment is processed securely (Paystack). The moment payment confirms, the name is unmasked and the domain is locked to you.

**Step 3 — Lock, then register**
The domain is reserved under your account for 5 minutes. That window is enough to register at Dynadot, Namecheap, or Porkbun — the platform hands you direct links. After the window, the lock expires and the domain returns to the pool.

### The Lock, In Detail
The 5-minute lock is the anti-sniping guarantee:

- One active lock per domain — enforced by the database, not by convention
- Locks expire automatically every 30 seconds of cleanup
- If your payment completes, the lock is finalized; if you walk away, it releases
- Nobody can buy, reveal, or lock the same name while your lock is active

### Try Your Luck: The Same Lock, Gamified
The [Try Your Luck](/marketplace/try-your-luck) flow uses the identical lock mechanics — spin three boxes, pick one, and the revealed domain is locked exclusively to you. The difference is discovery: you choose the TLD, the platform chooses the name.

### Trust and Security
- Domain names are encrypted at rest (AES-256-GCM) — a database dump leaks nothing
- Payments go through Paystack with signature-verified webhooks
- Reveals are logged per user for audit
- No refunds on reveals (digital goods) — see [terms](/legal/terms)

## Links
- [Standard marketplace](/marketplace) — browse blind listings
- [Try Your Luck](/marketplace/try-your-luck) — spin for a domain
- [Pricing](/pricing) — reveal fee schedule
- [Terms](/legal/terms) — refund and digital goods policy

## Notes
- Use a step-by-step visual (numbered flow) — this page is the trust anchor for the whole marketplace
- Include a "what happens if I abandon payment" section — it's the most common question
- Reference the 30-second cleanup and 5-minute TTL as concrete engineering signals