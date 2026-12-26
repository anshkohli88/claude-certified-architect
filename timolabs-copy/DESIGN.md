# timolabs.dev: how the site is designed and built

Snapshot taken 5 December 2026 from https://www.timolabs.dev/ (164 pages).
Screenshots of the local copy are in `design-screenshots/`.

## 1. What it's built with

There's no framework. Every page is plain HTML written on the server, styled
with several layered CSS files, and made interactive with small vanilla JS
files. You don't need a build step to run it.

| Layer | What it does |
|---|---|
| `assets/style.css` (56 KB) | Base design system: colour tokens, type scale, `.wrap` containers, `.btn`, prose, tables, footer, light/dark themes |
| `assets/marketplace-review.css` | The newer "marketplace" look (`mp-*` classes): header, hero, cards, eyebrows, credentials, employer band |
| `assets/homepage-v2.css`, `homepage-v2-blocks.css`, `homepage-hero.css` | Homepage-only blocks (`v2-*` and `.cx` scoped components), forms, FAQ, hero cards |
| `assets/site-navigation.css/.js` | Sticky header, `<details>` dropdown menus, mobile hamburger |
| `assets/theme.js` | Light/dark theme (`localStorage['timo-theme']`, falls back to `prefers-color-scheme`) and the sticky CTA bar |
| `assets/consultant-enrollment.js`, `pass-order.js`, `public-mock-exams.js`, ... | Forms, checkout and the mock-exam engine. They all call `/api/...` on the live server |
| `assets/analytics.js` | PostHog and Microsoft Clarity. **The local copy replaces this with a no-op stub** |

SEO and content structure:
- Every page has a canonical URL, Open Graph and Twitter tags, plus a
  JSON-LD `@graph` (Organization, Service, FAQPage, BreadcrumbList, Article).
- `robots.txt` openly allows AI crawlers (GPTBot, ClaudeBot, PerplexityBot and
  others), and the site has a 160-URL sitemap. Most of the site is long-form
  answer pages built for search and AI-answer traffic: certification guides,
  each exam-domain topic, blog posts and mock exams.

## 2. Colour

Two palettes sit side by side. The base system is in `style.css`. The
homepage `.cx` blocks use their own slightly warmer, greener set.

### Base tokens (`style.css`)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#fffaf0` (cream) | `#0d0d10` | Page background |
| `--bg-2` | `#f8f1e5` | `#141419` | Panels, form cards |
| `--bg-3` | `#eee5d7` | `#1c1c22` | Deeper panels |
| `--text` | `#131316` | `#f2f2ef` | Body text |
| `--text-2` | `#5a5a63` | `#9d9da6` | Secondary text |
| `--text-3` | `#6c6c75` | `#808089` | Captions (raised to meet WCAG AA) |
| `--line` / `--line-2` | `#e3e2dd` / `#d2d1cb` | `#24242b` / `#33333c` | Hairline borders |
| `--accent` | `#c8421c` (burnt orange) | `#ff7a4d` | Links, primary buttons |
| `--accent-2` | `#a83614` | `#ff9470` | Hover |
| `--accent-bg` | `#fbf0eb` | `#241510` | Tinted callouts and hero |
| `--ok` | `#1c7a4a` | `#4ec98a` | Success |

### Homepage `.cx` tokens

`--bg #fffaf3`, `--surface #fffefb`, `--soft #f5eee4`, `--text #202321`,
`--muted #585d57`, `--accent #bc3d1c` (hover `#962d10`), `--accent-soft #fbe7db`,
and `--ink #1c302c`, a deep forest green used for the Timo Scout / MCP
blocks.

### Marketplace (`mp-*`) tokens

`--mp-paper #faf8f4`, `--mp-ink #23251f`, `--mp-accent #de6235`,
`--mp-line #dedbd3`, `--mp-muted #66665e`, `--mp-panel #f0ede6`.
Eyebrow rust: `#8c4b32`. Employer band (espresso): `#332e2b` / `#25211f`.

**What the palette is like:** warm off-whites (cream, parchment, sand)
everywhere. There's a single strong accent, burnt orange / terracotta, used
on the wordmark, primary buttons, check-marks, numbers and big figures. Two
dark "anchor" colours break up the long page: forest green (`#1c302c`) for the
AI-jobs/MCP section and espresso brown (`#332e2b`) for the employer section.
The colour scheme is close to Anthropic's own.

## 3. Typography

- **Inter** (self-hosted variable woff2) for everything. Weights used are
  400, 600 and 700, plus in-between weights like 620, 640, 650, 680 and 750,
  which the variable font allows.
- **JetBrains Mono** for small tags and code (`.mono`, e.g. the `CCAR-F` pill).
- Body: 17px / 1.62, letter-spacing `-0.011em`, antialiased.
- Headings use tight tracking (`-0.028em`; hero `-2px`), line-height ~1.08–1.16,
  and `text-wrap: balance`.

| Element | Size |
|---|---|
| Hero h1 (`.mp-hero h1`) | `clamp(36px, 4.2vw, 57px)`, letter-spacing -2px |
| Base h1 | `clamp(2.1rem, 5.2vw, 3.15rem)` |
| Section h2 | 34–35px (`clamp(1.55rem, 3.4vw, 2.05rem)` on inner pages) |
| Card h2/h3 | 21–32px, letter-spacing -.4 to -.9px |
| Lede | 19–20px, muted colour |
| **Eyebrow** | 11px, weight 750, UPPERCASE, letter-spacing 1.8px, rust `#8c4b32` |
| Card kicker | `01 / LEARNING ACCESS`: small caps-style numbered label |
| Big stats | 36px / 650 in accent (`US$10`, `200+`) |

## 4. Layout and spacing

- Containers: `.mp-wrap` = `min(1200px, 100% - 64px)`; `.wrap-wide` 1180px;
  `.wrap` **860px** for reading pages (certification guides, blog).
- Sections: 65–76px vertical padding, separated by 1px hairlines
  (`border-top: 1px solid var(--line)`). Background tints alternate between
  cream, sand, peach, forest green and espresso.
- Grids: 2-col (copy + form, `0.82fr / 1.18fr`), 3-col (journey steps), 4-col
  (badges, hiring options). Everything drops to one column below **700px**.
  Other breakpoints are 767px and 1000px.
- Radii: buttons 7px, inputs 8px, cards 12px, big cards and forms 15–16px,
  chips 20px (pill).
- Shadows are barely there: `0 1px 2px rgba(0,0,0,.05), 0 8px 24px rgba(0,0,0,.05)`.
  Depth comes mostly from borders and tints.

## 5. Components

- **Header:** sticky, 88px tall, cream with 98% opacity and a bottom hairline.
  On the left is the wordmark "TIMO" (orange, widely letter-spaced PNG), then a
  vertical divider, then a small "By Amotion AI". The nav has plain links plus
  `<details>` dropdowns ("For consultants", "Learn & practise") with a CSS
  chevron. Its dropdown panel is a rounded card with a soft shadow. On the right
  are an outlined "Sign in" button and a filled orange "Join Timo ↗". On mobile
  the nav becomes a hamburger.
- **Buttons:**
  - Primary: solid accent, white text, weight 650, 13×20 padding, 7px radius,
    a trailing `→` or `↗`.
  - Secondary/ghost: transparent with a hairline border.
  - Light: cream button on dark sections.
  - Hover darkens the button (`filter: brightness(.94)` or a darker accent).
- **Hero "path" cards (homepage):** four cards in a grid, each with a numbered
  kicker, a corner arrow (`↗` or `↓`), a heading, short copy, a ✓ checklist
  (orange ticks), and a button pinned to the bottom. Each card has its own tint:
  peach, white, forest green (with a mascot and an "MCP" pill) and sand.
- **Partner strip:** a short attribution sentence and greyscale-ish partner logos.
- **Credential badges:** a 4-col grid of 164px badge images with a bold caption
  and a small uppercase subcaption.
- **Numbered steps:** `01 / 02 / 03` in accent above an h3, plain copy, and a
  button.
- **Forms:** inside a rounded card (`--bg-2`, 1px border). Labels are 0.88rem
  and 600 weight, and sit above 46px inputs. Two-column field grid. Errors are
  red `#b42318` with `aria-invalid`. Each form has an off-screen honeypot field.
- **Dark MCP band:** forest-green background, a "MCP" pill, a two-line h2,
  and a diagram of concentric rings ("Your AI assistant ↔ Timo Scout MCP").
- **Referral stats:** three bordered tiles with big orange figures.
- **Employer band:** espresso background, four dark cards (Advisory / Project
  delivery / Consulting capacity / Full-time hiring), and a cream CTA.
- **FAQ:** `<details>` accordion with hairline dividers and a `+`/`−` marker
  added with `::after`.
- **Footer:** sand background, wordmark, an author byline with a headshot and
  social icons, and four link columns (Explore, Learning & Certifications,
  Resources, Company). Below that are a boxed "Hire AI consultants" CTA and a
  legal disclaimer.
- **Reading-page template** (certification guides, blog posts): 860px column,
  breadcrumb, mono exam-code pill, big h1, a "current official guide" note, and
  a callout with a 4px accent left border on a cream panel. Fact tables have
  a tinted header column. A sticky enrol bar (`.paybar`) appears on some pages.

## 6. Homepage section order

1. Hero: eyebrow, h1, lede, 4 path cards, partner attribution
2. "200+ professionals certified through Timo": credential badges
3. OpenAI PartnerU badge paths
4. "Prep and practice for 70+ AI certifications": 3 steps and exam-guide tabs
5. Consultant enrollment: copy with an inclusions list, and the enrollment form
6. Timo Scout ("Find AI jobs. From your AI assistant."): dark green MCP band
7. Become a Timo referral partner: stats tiles and an interest form
8. Employers: "Choose how you want to hire AI expertise" (espresso band)
9. "Tell us about the role or project": hiring requirement form
10. FAQ
11. Footer

## 7. Interaction and accessibility details

- `scroll-behavior: smooth` with `scroll-padding-top: 110px`, so anchors clear
  the sticky header.
- `:focus-visible` gives a 3px orange outline with a 5px offset.
- Comments in the CSS show the team checked contrast (text colours were raised
  to pass AA at 4.5:1).
- `<details>`/`<summary>` handle menus and accordions, so they work without JS.
- Before first paint, an inline script adds a `js` class and applies the saved
  theme, so the page doesn't flash the wrong theme.
- **Quirk:** dark mode is only partial on the homepage. The hero cards go dark,
  but the `mp-*` marketplace sections keep their light backgrounds (see
  `design-screenshots/02-hero-dark.png`). Inner pages switch fully.

## 8. What was changed in the local copy

- Links rewritten to relative paths, so the copy browses offline.
- `?v=...` cache-buster file names normalised (e.g. `homepage-hero.css`).
- Inter and JetBrains Mono from Google Fonts saved under
  `assets/fonts/google/` (inner pages used to load them from Google).
- `analytics.js` swapped for a stub. The PostHog key attributes were removed
  from every page, so the copy sends no tracking.
- A few extra linked pages were pulled in (`faq`, `practice-test-offer`,
  `pass-terms`, the affiliate article) along with the sample files under
  `assets/question-series/`.
- **Not functional offline:** forms, checkout, sign-in, and anything else that
  calls `/api/...` (those requests just fail locally). Payment links
  (`/consultant-payment`, `/passes/buy`) and the YouTube embeds still point at
  the live sites.

---

# TimoScout (timoscout.com): the sister product

Studied 6 December 2026. TimoScout is an AI-jobs board run by Amotion AI,
the same company behind Timo Labs. Its main idea is an **MCP connector**: you
add `https://mcp.timoscout.com/mcp` to Claude or ChatGPT, then search jobs,
tailor a resume and apply from inside the chat. Employers can post roles and
search candidate profiles the same way.

## 9. Product and funnel

| Piece | What it does |
|---|---|
| Job catalogue | Each day it checks 9,000+ employer career sites. A model keeps only roles involving real AI work at 2+ years' experience, posted in the last 30 days, and re-checks daily that they're still open (about 4.8k jobs from 1.6k employers) |
| Enrichment | Keeps the employer's own wording, then adds pay compared with similar roles, how common each skill is, and the employer's other AI openings |
| MCP server | Searching works without an account. OAuth sign-in lets candidates apply (the assistant drafts a resume and application, the user confirms, then it's sent) and lets approved employers post jobs and search shared profiles |
| SEO pages | Generated browse pages by role, skill, location and company ("Claude jobs", "MCP jobs", "AI jobs in London"), plus a jobs report and a blog |
| Cross-sell | "Build the skills for your next role" links to Timo certification prep |

How it ties into Timo Labs: Timo Labs (paid certification prep and the
consultant programme) leads to a Timo expert profile. TimoScout (a free job
board, plus discovery inside Claude and ChatGPT) makes that profile visible
to employers, who can hire through Timo Labs.

## 10. Visual design

It uses the same family as timolabs.dev, but cleaner and more like a product page.

| Token | Light | Dark |
|---|---|---|
| `--bg` | `#fbf8f3` | `#141210` |
| `--paper` | `#fff` | `#1c1a17` |
| `--ink` / `--ink-2` / `--ink-3` | `#1c1a17` / `#55504a` / `#7a736b` | `#f3eee7` / `#c9c1b6` / `#9a9187` |
| `--line` / `--line-2` | `#e7e1d8` / `#d9d1c5` | `#2e2a25` / `#3b362f` |
| `--accent` | `#e2582b` | `#f06a3b` |
| `--accent-ink` (text on light) | `#b8411a` | `#ff8a5e` |
| `--accent-soft` | `#fdeee6` | `#2b1c15` |
| `--band` | `#f4ede3` | `#1f1b17` |
| `--r` (radius) | 12px | |

Unlike Timo Labs, dark mode is complete: it follows `prefers-color-scheme`
and changes the whole token set.

- **Type:** Inter 400–800 (from Google Fonts), with a heavier 800-weight hero
  than Timo Labs.
- **Header:** the orange "TIMO" logo, a divider, then "TimoScout". Nav: Job
  Board, TimoScout MCP and a Resources dropdown. On the right: Sign in, a
  filled "Employee sign up" button and an outlined "Employer section" button.
- **Hero:** centred, with an orange eyebrow ("For people building a career in
  AI") and a two-line h1 whose last phrase, "Claude and ChatGPT", is in the
  accent colour. Live counts sit in the copy ("Find 4,808 AI jobs"). Then
  a primary button (Connect MCP ↗), an outline button (Browse jobs ↗) and a
  small employer link, over a faint peach radial glow.
- **Signature component: mock chat panels.** Three phone-width cards drawn to
  look like the Claude app (serif "Claude" title, user message bubble, an
  orange starburst next to "Connecting to TimoScout ✓" tool steps, a result
  card, a reply box with an orange send button). Each one shows a feature:
  finding jobs, tailoring a resume, and an employer finding candidates.
  This explains MCP by showing it rather than describing it.
- **Employer block:** the same structure with "01 / Publish a role" and
  "02 / Find people" chat demos.
- **MCP explainer:** a diagram (Claude / ChatGPT, MCP connection, TimoScout)
  with example prompts in quote marks.
- **Job list:**
  - Search bar (keyword plus a location select with about 70 countries).
  - Quick-start chips (Claude Code, AI engineering, Remote).
  - A "Catalogue updated <date>" freshness line.
  - Job rows: title, company, location and age, salary range, skill tags.
- **Browse grids:** by role (job count and typical pay), by location and by
  skill (counts).
- **Copy style:** concrete numbers everywhere (job counts, employer counts,
  pay ranges, update dates) for credibility. Honest disclaimers ("Timo is not
  affiliated with Anthropic or OpenAI").
- **Responsive:** breakpoints are around 900, 850, 780, 640 and 600px.
