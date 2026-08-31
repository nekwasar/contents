# Contents Repository

> Centralized content repository for all platforms built by Nekwasar.
> Each platform has its own directory with page-level content files.
> An AI code agent reads this README, navigates the codebase, and writes content for each page.

---

## How This Repository Works

1. **Pick a platform** (e.g., `ceche/`)
2. **Read this README** for the content creation protocol
3. **Navigate to each page folder** and read the `.md` skeleton file
4. **For each page**, follow Section 2 (Body Building) to research and write content
5. **Write the final content** into the same `.md` file, replacing the skeleton

---

## Section 1: Skeleton (Per-Page Reference)

Every page folder contains a `.md` file with the following skeleton structure. The AI agent reads this FIRST to understand what the page is about.

### Skeleton Format

```markdown
# [Page Name]

## Route
`/path/to/page`

## Purpose
[1-2 sentences explaining what this page does]

## Target Audience
[Who this page is for]

## Key Features
- [Feature 1]
- [Feature 2]
- [Feature 3]

## Related Pages
- `/related-page-1` (description)
- `/related-page-2` (description)

## Current Status
[Built / Placeholder / Needs creation] — [brief note on current state]

## Content Needs
- [What content is needed for this page]
- [Specific sections or elements required]
```

### How to Read the Skeleton

- **Route**: The URL path for this page in the platform
- **Purpose**: Why this page exists — the core value proposition
- **Target Audience**: Who reads this page — this determines tone and depth
- **Key Features**: The main capabilities or information this page delivers
- **Related Pages**: Pages this one should link to (minimum 2 required)
- **Current Status**: Whether the page exists, is a placeholder, or needs creation
- **Content Needs**: Specific content gaps that need to be filled

---

## Section 2: Body Building (Content Creation Protocol)

This is the core instruction set for the AI agent. Follow these steps for EVERY page.

### Step 1: Understand the Niche

Before writing any content, understand the platform's niche:

- **What industry**: Research the specific industry the platform operates in
- **Who are the users**: Understand the personas (investors, founders, agencies, etc.)
- **What problems does it solve**: Map features to user pain points
- **What's the competition**: Identify 3-5 direct competitors and 2-3 adjacent tools

### Step 2: Web Research Protocol

For each page, the agent MUST perform web research to gather:

#### What to Search
1. **Competitor pages** — Find how similar platforms describe their equivalent features
2. **Industry terminology** — Learn the correct jargon and technical terms
3. **User language** — How do real users talk about these problems (Reddit, forums, Quora)
4. **Enterprise B2B patterns** — How do SaaS platforms in this niche structure their pages
5. **SEO best practices** — Meta titles, descriptions, keyword placement

#### How to Verify
- Cross-reference information across 2-3 sources
- Prefer official documentation over blog posts
- Check that statistics and claims are current (within 12 months)
- Verify competitor feature descriptions match their actual product

#### Search Queries to Run
For each page, search for:
- `[feature name] [industry] platform` — understand how competitors describe similar features
- `[industry] [persona] workflow` — understand user journeys
- `[feature] enterprise SaaS` — B2B page patterns
- `[industry] glossary OR terminology` — learn correct jargon
- `site:reddit.com [industry] [problem]` — user language and pain points

### Step 3: Tone Guidelines

The platform's content must follow these tone rules:

#### Enterprise B2B Tech Persona
- **Confident but not arrogant** — "We do X" not "We're the best at X"
- **Technical but accessible** — Use industry terms but explain them simply
- **Data-driven** — Reference specific metrics, numbers, and outcomes
- **Solution-focused** — Lead with the problem, then the solution

#### Writing Style
- **Short sentences** — Average 15-20 words per sentence
- **Active voice** — "Ceche finds domains" not "Domains are found by Ceche"
- **Concrete over abstract** — "$79/mo for 30 appraisals" not "affordable pricing"
- **No buzzwords** — Avoid "synergistic", "cutting-edge", "revolutionary"
- **Parallel structure** — Keep similar items in the same grammatical form

#### Words to Use
- Find, discover, analyze, evaluate, reveal, acquire, protect, optimize
- Premium, valuable, brandable, scalable, secure, fast, accurate
- Investor, founder, agency, developer, team

#### Words to Avoid
- Cheap, budget, basic (use "free tier" or "starter" instead)
- Best, #1, leading (use specific metrics instead)
- Revolutionize, disrupt, game-changing
- Stuff, things, stuff like that (be specific)

### Step 4: Content Structure by Page Type

Different page types have different content requirements. Every section must have 3-5 paragraphs of substantive content — not bullet-point summaries.

#### Tool Pages (tools/*)
```
1. Hero: What this tool does + who it's for (2-3 sentences)
2. How it works: 3-step process with concrete examples
3. Key metrics: What data you get, explained in plain language
4. Use cases: 2-3 specific scenarios with named personas
5. Pricing: What tier unlocks this tool, what you get
6. Comparison: How it differs from competitor approaches
7. CTA: Try it now / Learn more (with link)
```
Each section must be 3-5 paragraphs. Include specific data points, competitor comparisons (e.g., "GoDaddy's GoValue gives one number; Ceche shows 16 dimensions"), and use case examples.

#### Solution Pages (solutions/*)
```
1. Hero: Who this is for + the core problem (2-3 sentences)
2. Pain points: 3 specific problems with concrete examples
3. How Ceche helps: Feature → benefit mapping with data
4. Workflow: Step-by-step how this persona uses the platform
5. Results: What outcomes to expect, with metrics
6. Pricing: What tier fits this workflow
7. CTA: Get started / See pricing (with link)
```
Each persona page must feel different — vary section order, emphasis, and visual treatment. Include workflow examples.

#### Resource Pages (resources/*)
```
1. Title + subtitle (clear value proposition)
2. Key takeaways: 3-5 bullet points with substance
3. Detailed content: 2-3 sections with 3-5 paragraphs each
4. Data points: Market stats, examples, comparisons
5. Related resources: Links to 3+ other platform pages
6. CTA: Read more / Subscribe / Download (with link)
```
Resource pages must be the most content-rich — they're the knowledge layer.

#### Marketplace Pages (marketplace/*)
```
1. What this marketplace section does (2-3 sentences)
2. How the process works: step-by-step with specifics
3. Pricing: Clear fee structure, no hidden costs
4. Trust signals: Verification, escrow, encryption
5. Use cases: Who uses this and why
6. Comparison: How it differs from competitor approaches
7. CTA: Browse / List / Buy (with link)
```
Marketplace pages must build trust — include specific numbers, process details, and competitor differentiation.

#### Legal Pages (legal/*)
```
1. Effective date
2. Clear section headings (numbered)
3. Full legal language (lawyer-ready)
4. Specific terms for each feature (reveals, marketplace, subscriptions)
5. Contact for questions
```
Legal pages must be professional and complete — no casual language, no marketing tone.

#### Company Pages (company/*)
```
1. Mission / What we do
2. What we're NOT (positioning)
3. How we build (transparency)
4. Team (or "the team" if no bios yet)
5. Open roles / Apply CTA
```

### Step 4b: Content Depth Requirements

**Every page must have substantial content.** Minimum requirements:

| Element | Minimum | Target |
|---------|---------|--------|
| Hero section | 2 sentences | 3 sentences |
| Each body section | 2 paragraphs | 3-5 paragraphs |
| Data points per page | 2 | 5+ |
| Competitor comparisons | 1 | 2-3 |
| Use case examples | 1 | 2-3 |
| Total page length | 100 lines | 150-250 lines |

**What "substantial" means**:
- Each paragraph must have 2-4 sentences
- No paragraph should be a single sentence
- Include specific numbers ("$79/mo for 30 appraisals" not "affordable pricing")
- Include competitor context ("GoDaddy's GoValue gives one black-box number")
- Include user context ("An investor scanning 50 words × 4 TLDs checks 200 names")
- Include outcome context ("The result: data-driven decisions, not guesswork")

**What "brief" looks like (DON'T DO THIS)**:
```
### Hero
Know what's available. Know what it's worth. Own it first.
```
One sentence is not enough. Expand to 2-3 sentences with supporting context.

### Step 5: SEO Requirements (MANDATORY)

Every page MUST include optimized SEO metadata. This is not optional.

#### Meta Title (50-60 characters)
- Start with the primary keyword
- Include the brand name at the end
- Use separators: `|` or `—` (not `-` or `:`)
- Examples:
  - ✅ `Domain Appraisal Tool — 16-Dimension Value Estimator | Ceche`
  - ✅ `Premium Domain Marketplace — Blind Listings, Pay to Reveal | Ceche`
  - ❌ `Login` (too generic, no keyword)
  - ❌ `Ceche Blog` (no topic keyword)

#### Meta Description (150-160 characters)
- Start with primary keyword
- Include 1-2 secondary keywords
- End with a benefit or CTA
- Use active voice
- Examples:
  - ✅ `Search any domain for instant availability, WHOIS details, and a Premium/Mid/Low value rating. Then appraise it with the full 16-dimension engine.` (156 chars)
  - ✅ `Ceche pricing: free appraisals daily, Premium Startup at $79/mo for 30 appraisals + scanner, Premium Enterprise at $129/mo for unlimited.` (154 chars)
  - ❌ `Log in to your account` (no keyword, no value prop)

#### H1 Tag
- One per page
- Must include or closely mirror the primary keyword
- Should match or closely match the meta title

#### H2/H3 Tags
- Include secondary keywords naturally
- Each section header should be keyword-rich but readable
- Use question-form H2s where appropriate ("How does domain appraisal work?")

#### Content Keywords
- Primary keyword: mentioned 3-5 times in body text
- Secondary keywords: mentioned 1-2 times each
- LSI keywords: naturally woven into paragraphs
- Avoid keyword stuffing — write for humans first

#### Internal Linking (SEO Value)
- Every page links to 2+ other pages
- Anchor text should include keywords where natural
- Link to high-value pages (pricing, appraisal, marketplace) from every page

### Step 6: Cross-Linking Rules

Every page MUST link to at least 2 other pages. Link placement guidelines:

- **In body text**: Natural contextual links (e.g., "See our [16-dimension framework](/resources/16-dimension-framework)")
- **In CTAs**: Action-oriented links (e.g., "Start with 3 free appraisals →")
- **In related sections**: "Related: [Page Name](/path)" at the bottom
- **In navigation**: Already handled by the mega menu (don't duplicate)

### Step 7: Design Rules Compliance

Content must comply with the platform's design rules (from `AGENTS.md`):

1. **No duplicate templates** — Each page has a unique layout
2. **No duplicate sections** — Each section has distinct visual treatment
3. **Card UI banned** — Max 1 card per page, only if necessary
4. **No empty pages** — Every page filled with meaningful content
5. **5+ unique UI elements** — Each page has sufficient component variety
6. **2+ outbound links** — Every page links to other platform pages

---

## Content Output Format

When writing content for a page, output it in this format within the `.md` file. Every section must be substantial — no single-sentence paragraphs.

```markdown
# [Page Name]

## Meta
- **Title**: [50-60 char meta title, primary keyword first, brand last]
- **Description**: [150-160 char meta description, keyword + value prop + CTA]
- **Keywords**: [primary keyword], [secondary keyword], [tertiary keyword], [LSI keyword]

## Content

### [H1 — primary keyword included]
[2-3 sentence hero with hook, value prop, and who it's for]

### [H2 — secondary keyword]
[3-5 paragraph section with concrete examples, data points, and competitor context]

### [H2 — secondary keyword]
[3-5 paragraph section with use case examples and outcomes]

### [H2 — secondary keyword]
[3-5 paragraph section with pricing, comparison, or trust signals]

## Links
- [Link text](/path) — [1 sentence explaining why this link matters]
- [Link text](/path) — [1 sentence explaining why this link matters]
- [Link text](/path) — [1 sentence explaining why this link matters]

## Notes
- [Implementation notes for the developer]
```

### Content Depth Rules

1. **Every section must have 3-5 paragraphs** — no single-sentence sections
2. **Every paragraph must have 2-4 sentences** — no one-liner paragraphs
3. **Include 5+ data points per page** — numbers, percentages, comparisons
4. **Include 2-3 competitor comparisons** — "GoDaddy does X; Ceche does Y"
5. **Include 2-3 use case examples** — named personas, specific scenarios
6. **Total page length: 150-250 lines** — this is the minimum for a real page

### Legal Page Special Rules

Legal pages (terms, privacy, cookies) must be written in **professional lawyer-ready format**:
- Numbered sections with clear headings
- Specific language for each feature (reveals, marketplace, subscriptions)
- Defined terms section at the top
- Effective date clearly stated
- Contact information for questions
- No casual language, no marketing tone
- Cross-references to other legal pages

---

## Research Checklist

Before writing content for ANY page, complete this checklist:

- [ ] Read the skeleton `.md` file for the page
- [ ] Understand the page's purpose and target audience
- [ ] Search for 3 competitor descriptions of similar features
- [ ] Search for industry terminology and jargon
- [ ] Identify the user's primary pain point for this page
- [ ] Determine the page's role in the user journey
- [ ] Check what related pages exist and should be linked
- [ ] Review the tone guidelines for appropriate voice
- [ ] Plan the content structure (which template fits)
- [ ] Outline the SEO elements (title, description, keywords)

---

## Niche-Specific Notes

Each platform directory may contain a `NICHE.md` file with niche-specific instructions. If present, the agent MUST read it before starting content creation for that platform.

The `NICHE.md` file contains:
- Industry-specific terminology
- Competitor landscape
- User persona details
- Domain-specific content requirements
- Regulatory or compliance notes
