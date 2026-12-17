---
name: website-seo-audit
description: Audit any website for the SEO problems that stop it showing on Google, then produce a prioritised fix list with exact title, meta description and heading rewrites. Use when a site is not ranking, not indexed, or before launching/redesigning a website.
---

# Website SEO Audit

Most websites do not fail on Google because of design. They fail because Google cannot clearly tell what the page is about, who it is for, or whether it is worth indexing. This skill runs a complete, practical SEO audit on any website and returns fixes in priority order, with the actual rewritten text, not vague advice.

## When to use this skill
- A website is not appearing on Google, or ranks below competitors for its own name or service.
- Before launching a new website or after a redesign.
- A client asks "why is my site not getting visitors from Google?"
- After submitting a sitemap in Google Search Console and wanting to check the basics are right.

## Inputs to collect first
Ask for, or detect from the project: the live URL (or local project files), the business/person name, the main service or topic, the target city/country if local, and the 3-5 search phrases the owner wants to be found for. If any input is missing, state your assumption in the report instead of inventing facts.

## Audit process (follow in order)

### 1. Indexability
- Check the page returns HTTP 200 and is not blocked by robots.txt or a `noindex` meta tag.
- Check a sitemap.xml exists, lists the important pages, and uses the same domain/protocol as the live site.
- Check canonical tags point to the preferred URL (one version only: www or non-www, https only).
- Flag duplicate versions of the same page (trailing slash, query parameters, staging domains).

### 2. Title and meta description (every important page)
- Title: 50-60 characters, main keyword/service first, brand name last, unique per page. No keyword stuffing.
- Meta description: 140-160 characters, says what the visitor gets, includes the service and location if local, ends with a reason to click. Unique per page.
- Rewrite weak ones and show before/after in the report.

### 3. Headings and content
- Exactly one H1 per page that matches the page's main topic and the title's promise.
- H2/H3 structure that a reader can scan; keywords used naturally, never forced.
- The first 100 words answer: who this is, what they offer, who it is for, and where.
- Enough real content to be worth indexing (thin placeholder pages get flagged).
- Internal links: every important page reachable within 3 clicks, descriptive anchor text (never "click here").

### 4. Images and media
- Every meaningful image has descriptive alt text; decorative images have empty alt.
- File names describe the image (salon-booking-dashboard.png, not IMG_2041.png).
- Images compressed and sized for the layout; lazy-load below-the-fold images.

### 5. Speed and mobile
- Page is usable on a 360px-wide phone: no horizontal scroll, tap targets at least 44px, text readable without zoom.
- Largest contentful element loads fast: hero image optimised, no render-blocking bloat, fonts limited to the weights actually used.
- Report anything that would obviously hurt Core Web Vitals, with the fix.

### 6. Trust and local signals
- Business/person name, services and location stated in plain text on the page (not only inside images).
- Contact route visible (form, email or phone) and working.
- Links to real profiles (GitHub, LinkedIn, Google Business Profile) where relevant.
- For local businesses: name, address and phone consistent everywhere they appear.

### 7. Structured data and sharing
- Open Graph title, description and image set so shared links look professional.
- Schema.org markup where it fits (LocalBusiness, Person, FAQPage, Product) with only true information.
- Favicon present; 404 page helpful and linking back to main pages.

## Output format (always use this structure)
1. **Verdict** — 2-3 sentences: is the site indexable and clear to Google, and what is the single biggest blocker?
2. **Critical fixes** — problems stopping indexing or ranking, each with the exact fix (rewritten title/meta/heading text included).
3. **Important improvements** — ranked by likely impact.
4. **Nice to have** — polish items.
5. **Checklist table** — every audit area above marked Pass / Fix / Not checked, with one-line evidence.
6. **What I could not check** — anything needing Search Console, analytics or server access, stated honestly. Never invent traffic, ranking or index data you did not see.

## Rules
- Evidence over opinion: quote the actual title, heading or missing tag you found.
- Prioritise ruthlessly: 5 fixes that matter beat 40 generic tips.
- No black-hat tactics: no keyword stuffing, hidden text, bought links or fake reviews. Recommend only what you would defend to the client.
- Never promise a ranking position. Promise a site Google can understand and users want to click.
- Keep rewrites in the site's own voice and language.

## Example
Input: a developer portfolio at example.com, wants to rank for their own name and "web developer".
Findings (abridged): Title was "Home" (Fix). Meta description missing (Fix). One H1 present but it said only "Welcome" (Fix). Sitemap present and submitted (Pass). Hero image 2.4 MB PNG (Fix).
Rewrites delivered: Title "Alex Khan | Web Developer — Websites & Web Apps"; meta "Alex Khan builds fast, mobile-first websites and web apps for businesses and startups. See projects and get a free first consultation."; H1 "Websites and web apps, built to turn visitors into customers."
Verdict: indexable, but Google had no clear signal what the page was about; the three rewrites above are the highest-impact fix.

## Install
- **Claude Code:** save this file as `.claude/skills/website-seo-audit/SKILL.md` in your project (or `~/.claude/skills/website-seo-audit/SKILL.md` for all projects), then ask: "Use the website-seo-audit skill on https://your-site.com".
- **Cursor:** save as `.cursor/rules/website-seo-audit.md` in your project, then reference it in chat with `@website-seo-audit`.
- **Antigravity:** save as `.agent/skills/website-seo-audit/SKILL.md` in your workspace and invoke it by name in the agent panel.
- **Windsurf:** save the content as a rule in `.windsurf/rules/website-seo-audit.md`, then ask Cascade to run the audit on your URL.
- **Any other AI IDE:** paste this file into the chat and say "Follow this skill and audit https://your-site.com".

## License
MIT. Use it freely with credit to Zaid Iqbal Khan.
