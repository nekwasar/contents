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

Different page types have different content requirements:

#### Tool Pages (tools/*)
```
1. Hero: What this tool does (1 sentence)
2. How it works: 3-step process
3. Key metrics: What data you get
4. Use cases: 2-3 specific scenarios
5. CTA: Try it now / Learn more
```

#### Solution Pages (solutions/*)
```
1. Hero: Who this is for (persona name)
2. Pain points: 3 problems this persona faces
3. How Ceche helps: Feature → benefit mapping
4. Results: What outcomes to expect
5. CTA: Get started / See pricing
```

#### Resource Pages (resources/*)
```
1. Title + subtitle
2. Key takeaways (3-5 bullet points)
3. Detailed content sections
4. Related resources (links)
5. CTA: Subscribe / Download / Contact
```

#### Marketplace Pages (marketplace/*)
```
1. What this marketplace section does
2. How buying/selling works (step by step)
3. Pricing transparency
4. Trust signals (escrow, verification)
5. CTA: Browse / List / Buy
```

### Step 5: SEO Requirements

Every page must include:

- **Meta title**: 50-60 characters, includes primary keyword
- **Meta description**: 150-160 characters, compelling copy with CTA
- **H1**: One per page, includes primary keyword
- **H2/H3**: Section headers with secondary keywords
- **Internal links**: Minimum 2 links to other pages in the platform
- **Alt text**: For all images (descriptive, keyword-rich)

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

When writing content for a page, output it in this format within the `.md` file:

```markdown
# [Page Name]

## Meta
- **Title**: [50-60 char meta title]
- **Description**: [150-160 char meta description]
- **Keywords**: [primary, secondary, tertiary keywords]

## Content

### [Section 1 H2]
[Content for section 1]

### [Section 2 H2]
[Content for section 2]

### [Section 3 H2]
[Content for section 3]

## Links
- [Link text](/path) — [description]
- [Link text](/path) — [description]

## Notes
[Any implementation notes for the developer]
```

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
