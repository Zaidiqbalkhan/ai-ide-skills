---
name: professional-product-builder
description: One complete development operating system for AI IDEs. Use for ANY website, web app, dashboard, booking system, store, portfolio or product build, redesign or improvement. Covers product planning, design research, clean professional UI without the AI-slop look, design systems, building working flows, token/context efficiency, code quality, testing, SEO, deployment and iteration — in any technology.
---

# Professional Product Builder

One skill. The complete process for building a professional digital product —
website, web app, dashboard, booking system, online store, portfolio, or
internal tool — without the generic "AI slop" look and without wasting tokens.

AI IDEs are powerful, but with one-line prompts they guess: generic purple
gradients, glass cards, emoji icons, static screens that do nothing, and
endless regenerations that burn context. This skill replaces guessing with a
proven process: **plan → research → design system → build working flows →
test like a user → deploy → iterate.**

It works in Antigravity, Claude Code, Cursor, Windsurf, Copilot, or any
agent that reads Markdown instructions, and with any stack the project needs.

---

## Quick start (the 60-second version)

1. **Clarify** — goal, users, main action, scope. Ask only what is missing;
   state sensible defaults for the rest.
2. **Plan** — pages/screens, features (MVP vs later), data model, success
   criteria. Write the plan down before writing code.
3. **Research the category** — how do professional products in this niche
   look and behave? Layout, color, type, icons, patterns.
4. **Define the design system** — colors, typography, spacing, components,
   states. One identity, used consistently.
5. **Build working flows** — real interactions, validation, empty/error/
   loading states, persistence. Never static mock screens.
6. **Work token-smart** — small focused tasks, reuse context, checkpoint
   notes, edit instead of regenerating.
7. **Test like a user** — build passes, flows work, mobile has no overflow,
   console is clean. Report honestly what was not tested.
8. **Deploy + hand over** — live demo, README with run instructions, clear
   next steps.

The rest of this skill is the full detail for each step, with checklists.
Use the quick start for small tasks; use the full process for real products.

---

## When to use this skill

- Building any website or web app from scratch ("make me a website/app for…")
- Redesigning something that looks generic, dated, or "AI-generated"
- Adding a major feature (booking, dashboard, store, admin panel, auth)
- Planning a product before committing to code
- Reviewing your own build before showing a client or launching
- Working in an AI IDE and wanting better output with fewer tokens

For deep, single-purpose jobs, focused companion skills can go further
(SEO audits, responsive checks) — but this skill alone covers the full
journey from idea to deployed product.

## Inputs to collect (ask only what is missing)

- **Product**: what is it, in one sentence? Website, app, or both?
- **Users**: who uses it, and what is the ONE main action they take
  (book, buy, enquire, sign up, manage)?
- **Owner goal**: more bookings, sales, leads, time saved, credibility?
- **Scope**: must-have features now vs later. Pages/screens expected.
- **Content**: real text, prices, photos, logo, brand colors — or permission
  to choose sensible placeholders (clearly marked as placeholders).
- **Constraints**: technology preference, budget, deadline, existing code,
  hosting, languages, payment or booking providers, device reality
  (low-end phones? offline use? slow connections?) — design and storage
  choices must fit the devices users actually have.
- **References**: products/sites the owner likes, and what they like about them.

Rules: never block the build on a long questionnaire. Batch questions into
one message. If the user cannot answer, choose a sensible default, state it
in one line, and continue. Never invent real-looking facts: no fake reviews,
fake prices presented as real, fake clients, or fake contact details.

---

## Phase 1 — Product planning (before any code)

Write a short plan first. Code written before planning is where tokens and
time get wasted.

### 1.1 Define the product

- One-sentence definition: "A ___ for ___ that lets them ___."
- Primary user and their main job-to-be-done.
- The owner's success metric: bookings/week, orders, enquiries, signups,
  hours saved. If it cannot be observed, sharpen it.
- What this product is NOT (explicitly out of scope).

### 1.2 Scope: MVP vs later

Split every feature into three lists:

| Bucket | Meaning |
| --- | --- |
| **MVP (now)** | Without this, the product does not work for its main action |
| **Next** | Valuable, but the product launches fine without it |
| **Later / never** | Ideas to park; do not build speculatively |

A feature enters MVP only if removing it breaks the main user journey.
Everything else waits. This single rule prevents bloated first versions.

### 1.3 Map the journeys

For each user type (visitor, customer, admin), write the 3–7 step journey
from entry to main action. Every screen must serve a step in a journey;
screens that serve no journey get cut.

### 1.4 Data model sketch

List the core entities and their key fields before building UI
(e.g. Service, Booking, Customer; Product, Order, Payment). Note:
what is stored, where (database / local storage / API), and what must
persist between visits. UI built without a data model gets rebuilt.

### 1.5 Success criteria

Write 3–6 checkable criteria, e.g. "A visitor can book a service in under
60 seconds on a phone", "Admin sees today's bookings without refreshing
manually", "Page loads in under 2.5s on 4G". These become the test list
in Phase 8.

### Planning checklist

- [ ] One-sentence product definition written
- [ ] Primary user + main action named
- [ ] MVP / Next / Later lists agreed
- [ ] User journeys mapped (entry → main action)
- [ ] Entities and storage sketched
- [ ] Success criteria are checkable, not vague ("looks nice" is not one)
- [ ] Defaults and assumptions stated in one place

---

## Phase 2 — Research before design

Professional products look the way they do for reasons. Before designing,
study the category — this is the step that separates a real product from a
recolored template.

### 2.1 Study 3–5 strong examples in the niche

For each, note: layout structure, navigation pattern, color usage,
typography, icon style, imagery, key components, interaction patterns,
and tone of copy. Category patterns differ and matter:

- **E-commerce**: product grids, filters, cart drawer, checkout steps,
  trust signals near price
- **Dashboards**: dense tables, stat cards with deltas, charts, filters,
  bulk actions, keyboard-friendly controls
- **Booking**: service list → date → time slots → details → confirmation;
  availability must be impossible to double-book
- **Restaurants/salons**: imagery-led, services + prices visible early,
  one-tap call/WhatsApp/book actions
- **Real estate**: search-first hero, listing cards with 3 key facts,
  filters, map/list toggle, sticky enquiry card
- **SaaS landing**: problem → product visual → features → proof → pricing → FAQ
- **Portfolios**: positioning headline, selected work with outcomes,
  services, contact path on every page

### 2.2 Extract the design language, then make it yours

Borrow the *patterns* (they are conventions users already understand), but
choose a distinct identity: palette, type pairing, spacing rhythm, icon
style, imagery treatment. Every product you build should look different
from the last one — same template with new colors is the fastest route to
looking amateur.

### 2.3 Note what to avoid

Write down the category's clichés and the generic AI defaults you will NOT
use (see Phase 3). Decide this before building, not after.

### Research checklist

- [ ] 3–5 category examples reviewed with notes
- [ ] Layout/navigation/component patterns identified
- [ ] Distinct identity chosen (not a copy, not your last project recolored)
- [ ] Clichés and defaults to avoid listed

---

## Phase 3 — Clean professional UI: the anti-AI-slop rules

"AI slop" is the instantly recognizable generic look. These rules remove it.

### 3.1 Banned defaults (use only with a deliberate, stated reason)

- Purple/blue decorative gradients, gradient text, glowing blobs/orbs
- Glassmorphism everywhere (frosted cards on gradient backgrounds)
- Emoji as icons, or mixed icon styles in one product
- Oversized rounded cards (huge radius on everything), pill-shaped everything
- Centered-everything layouts with identical card grids section after section
- Stock-photo hero with dark overlay + generic headline ("Welcome to…")
- Lorem ipsum, "Lorem"-style filler, or vague copy ("We provide solutions")
- Fake stats, fake testimonials, fake logos ("trusted by" with invented brands)
- Shadows on every element; borders AND shadows AND gradients at once
- Default framework look left untouched (default fonts, default blue buttons)

### 3.2 What professional UI does instead

- **One clear visual hierarchy per screen**: the eye lands on the main
  action first. Size, weight and spacing create hierarchy — not decoration.
- **Restrained color**: a neutral base, one primary brand color, one accent
  used sparingly, semantic colors only for meaning (success/warning/error).
- **Consistent icon set**: one professional icon library, one stroke weight,
  one size system. Icons support labels; they never replace clarity.
- **Real typography**: a deliberate type pairing, a size scale, comfortable
  line-height, left-aligned body text. Headlines say something specific.
- **Spacing system**: consistent scale (e.g. 4/8px steps), generous
  whitespace, aligned edges. Cramped or random spacing reads as amateur.
- **Real content**: specific services, real prices where known, honest
  placeholders clearly marked. Copy answers: what, who for, what next.
- **Category-true components**: tables that look like tables, calendars
  that behave like calendars, carts that total correctly.
- **Subtle motion**: transitions that explain change (slide, fade, expand),
  150–300ms, never decoration that delays the user. Respect
  `prefers-reduced-motion`.

### 3.3 The 5-second test

Show any screen for 5 seconds. A stranger should be able to say: what this
is, who it is for, and what to do next. If they cannot, fix hierarchy and
copy before adding anything.

### Anti-slop checklist

- [ ] No banned defaults without a stated reason
- [ ] One icon set, one stroke weight, consistent sizes
- [ ] Color is restrained; accent is used sparingly
- [ ] Typography is deliberate (pairing + scale + line-height)
- [ ] Spacing follows one scale; edges align
- [ ] Copy is specific; zero lorem ipsum; zero invented proof
- [ ] Passes the 5-second test on the main screens

---

## Phase 4 — Design system & theme

Define the system once, then reuse it. Consistency is what makes a product
feel designed rather than assembled.

### 4.1 Tokens

- **Colors**: background, surface, text primary/secondary, border, primary,
  accent, success, warning, error. Check contrast (body text ≥ 4.5:1).
- **Typography**: font families, size scale, weights, line-heights.
- **Spacing**: one scale used everywhere (margins, padding, gaps).
- **Radius & borders**: 1–2 radius values, one border color/weight.
- **Shadows**: at most 2–3 levels, used for elevation meaning, not decoration.

### 4.2 Components (define once, reuse everywhere)

Buttons (primary/secondary/ghost/danger), inputs, selects, cards, tables,
modals/drawers, toasts, badges, tabs, pagination, empty states. Each
component needs its states: default, hover, focus-visible, active,
disabled, loading, error, empty. A component without states is unfinished.

### 4.3 Theme identity

The theme must fit the niche and differ from your other products:
a law firm, a salon, a SaaS dashboard and a fashion store should not share
a palette, type pairing, or layout rhythm. State the identity in one line
("editorial light theme, ink text, one cobalt accent, hairline rules")
and hold every screen to it.

### Design system checklist

- [ ] Color/type/spacing/radius/shadow tokens defined in one place
- [ ] Contrast checked for text and interactive elements
- [ ] Core components defined with all states
- [ ] Theme identity stated in one line and applied consistently
- [ ] Dark mode only if it serves users — and then fully, not half-done

---

## Phase 5 — Building websites and apps

### 5.1 Stack choice

- Use the **latest stable** versions of the chosen tools; verify what is
  actually installed before claiming versions.
- Match stack to need: static site → static generator/plain HTML;
  interactive app → component framework (e.g. React + TypeScript + Vite +
  Tailwind); data-heavy → add a real backend/database (e.g. Postgres via
  Supabase/Neon + an ORM). Do not add a backend the product does not need,
  and do not fake one it does.
- Prefer boring, well-supported libraries over novelty. Every dependency
  must earn its place.

### 5.2 Architecture

- Clear folder structure by feature or layer; one responsibility per file.
- Separate data logic from presentation; keep business rules (pricing,
  availability, permissions) in one place, testable without the UI.
- Environment variables for secrets and config — never hard-code keys,
  passwords, or tokens in source. Never commit `.env` files.
- Seed realistic sample data for demos, clearly sample, never real-looking
  private data.

### 5.3 Working flows, not static screens

Every screen must DO something real:

- Create / edit / delete with validation and clear success/error feedback
- Search, filter, sort that actually change the list
- Status changes that update counts, totals and dashboards everywhere
- Forms: labels, validation messages next to fields, disabled-while-saving,
  success state, no silent failures
- Empty states that explain what to do next; loading states that do not
  shift layout; error states with a recovery action
- Persistence where users expect it (database, or local storage for demos —
  and say honestly which one it is)
- Confirmations for destructive actions; undo where feasible

If a button does nothing, it does not ship. Either wire it or remove it.

### 5.4 Responsive & mobile-first

- Design the phone layout first; most visitors are on mobile.
- No horizontal scrolling at 360px width. Tap targets ≥ 44px.
- Inputs at ≥ 16px font size so iOS does not auto-zoom.
- Navigation that works one-handed; primary action reachable by thumb.
- Test at 360 / 768 / desktop widths, not just by resizing once.

### 5.5 Accessibility basics

Semantic HTML, labels on all fields, alt text on meaningful images,
visible focus states, keyboard-operable controls, sufficient contrast,
headings in order. Accessibility is part of "professional", not a bonus.

### Build checklist

- [ ] Stack fits the need; versions verified, latest stable
- [ ] No secrets in code; config via environment variables
- [ ] Every control works; no dead buttons
- [ ] Validation, empty, loading, error and success states present
- [ ] Numbers/totals update when underlying data changes
- [ ] Mobile-first; no overflow at 360px; tap targets ≥ 44px
- [ ] Accessibility basics pass

---

## Phase 6 — Token & context utilization (work smart in AI IDEs)

Tokens are budget. Spend them on decisions and code, not on re-reading,
repeating and regenerating.

### 6.1 Plan first, generate once

- Agree the plan (Phase 1) before generating code. One plan + one build
  beats five regenerations of the wrong thing.
- For large builds, list files to create/change first, then work file by
  file. Never ask for "the whole app" in one prompt.

### 6.2 Small, focused tasks

- One task = one clear outcome ("add the booking form with validation"),
  not "build everything and make it nice".
- Give the agent the exact files/components involved instead of the whole
  repo. Point to the design tokens/component to reuse.
- Batch related questions into one message; batch small fixes into one
  edit pass instead of one prompt per typo.

### 6.3 Reuse context instead of re-sending it

- Keep a short project notes file (goal, stack, design identity, decisions,
  current state, next steps) and reference it instead of re-explaining.
- Summarize long conversations into checkpoint notes before context fills;
  carry the summary forward, not the whole transcript.
- Reference existing components/tokens by name ("use the primary button
  from the design system") instead of pasting their code again.
- Do not re-read files that have not changed; read only the parts a task
  touches (search first, then read the relevant section).

### 6.4 Edit, don't regenerate

- For small changes, request a targeted edit/diff, not a rewritten file.
- If output is 90% right, say exactly what the 10% is. "Redo it better"
  burns tokens and usually loses the good 90%.
- Keep generated code in files early; chat-only code gets re-pasted and
  re-billed every turn.

### 6.5 Checkpoint discipline

- After each working milestone: save/commit, update the notes file with
  what works, what is next, and known issues. A checkpoint makes the next
  session start in seconds instead of re-deriving state.
- State constraints once, in the notes/rules file (stack, theme identity,
  banned defaults, naming), so they do not need repeating per prompt.

### Token checklist

- [ ] Plan agreed before generation
- [ ] Tasks are small, single-outcome, with files named
- [ ] Project notes file exists and is referenced, not re-explained
- [ ] Small changes are edits, not regenerations
- [ ] Milestones checkpointed with state + next steps

---

## Phase 7 — Code quality

- **Readable first**: clear names, small functions, obvious structure.
  Clever code that nobody can maintain is a liability.
- **No dead code**: remove unused imports, components, styles and
  commented-out blocks before delivery.
- **Consistent patterns**: one way to fetch data, one way to handle errors,
  one form pattern. Mixed patterns signal generated-and-unreviewed code.
- **Error handling**: failures show the user something useful and log
  enough to debug; never swallow errors silently.
- **Security basics**: validate input on the server too, escape output,
  hash passwords with a proper algorithm, least-privilege API keys,
  secrets only in environment variables, dependencies kept updated.
- **Performance basics**: compress/resize images, lazy-load below the fold,
  avoid heavy libraries for simple jobs, cache static assets, keep bundles
  lean. Measure before optimizing exotic things.

### Quality checklist

- [ ] Names and structure are self-explanatory
- [ ] No dead code, no leftover debug output
- [ ] One consistent pattern per concern
- [ ] Input validated; output escaped; secrets out of source
- [ ] Images optimized; no obviously heavy dependencies

---

## Phase 8 — Testing & verification

"It builds" is not "it works". Test like a user, report like an engineer.

### 8.1 Minimum test pass

1. Production build + typecheck/lint pass clean.
2. Walk every main journey end to end as a new user would.
3. Exercise the edge cases: empty data, invalid input, duplicate actions
   (double-submit, double-booking), very long text, missing images.
4. Check numbers: totals, counts and dashboards change correctly when
   records are added, edited, deleted or change status.
5. Persistence: reload and confirm data that should survive, survives.
6. Mobile: 360px width, no horizontal overflow, tap targets usable.
7. Console: zero errors on main flows.
8. Fresh start: run the documented install/run steps from a clean copy.

### 8.2 Honest reporting

State plainly: what was tested, how, and what was NOT tested (e.g.
"Docker file verified by inspection, not run — no Docker on this machine").
Never claim a test that did not happen. Honest limits build trust;
discovered exaggerations destroy it.

### Testing checklist

- [ ] Build/typecheck clean
- [ ] Main journeys walked end to end
- [ ] Edge cases and invalid input handled
- [ ] Totals/counts verified after data changes
- [ ] Mobile 360px: no overflow
- [ ] Console clean; fresh-start steps verified
- [ ] Untested areas stated honestly

---

## Phase 9 — SEO & performance basics (websites)

- Unique, descriptive title + meta description per page (service/product +
  place where relevant); one H1 per page; headings in order.
- Semantic HTML (header/nav/main/section/footer), clean URLs, alt text.
- Open Graph tags so shared links look professional.
- `sitemap.xml` and `robots.txt` present and correct.
- Fast first load: optimized images, minimal blocking scripts, caching.
  Target: main content visible quickly on a mid-range phone.
- Local businesses: name/address/phone consistent everywhere; contact
  actions (call, WhatsApp, directions) one tap away.
- Never promise rankings. Do the fundamentals correctly and measure.

### SEO checklist

- [ ] Titles/descriptions unique and descriptive
- [ ] Semantic structure, one H1, alt text
- [ ] Open Graph, sitemap, robots in place
- [ ] Loads fast on mobile; images optimized

---

## Phase 10 — Deployment & handover

- **Live demo**: deploy so people can open and try it directly
  (Netlify/Vercel or the project's host). A link beats a screenshot.
- **README**: what it is, live link, screenshots, features, stack, exact
  run/build steps, configuration, honest limits (e.g. demo data,
  local-storage only, backend plan for production).
- **Rights/license clarity**: state the license or "all rights reserved"
  explicitly; client work and private data stay private.
- **Handover notes**: how to update content, where data lives, what the
  owner must provide (domain, real photos, payment keys), known limits,
  and the agreed next steps.
- **Verify after deploy**: open the live URL fresh, click the main journey,
  check mobile. Deployment is not done until the live site is checked.

### Deployment checklist

- [ ] Live URL works; main journey verified on the live site
- [ ] README complete with run steps and honest limits
- [ ] License/rights stated; no secrets or private data published
- [ ] Owner knows how to update content and what comes next

---

## Phase 11 — Iteration & feedback

- Collect feedback as specific observations ("the Book button is hard to
  tap on my phone"), not vague verdicts. Ask "what were you trying to do?"
- Prioritize: broken main journey → confusing → ugly → nice-to-have.
- Fix at the right layer (design token vs component vs page) so one fix
  heals every screen.
- Re-run the affected journey + build after each fix; check nothing else
  broke. Keep a short changelog/checkpoint note per iteration.
- When feedback conflicts with the plan, explain the trade-off and let the
  owner decide. Do not silently drop agreed scope, and do not silently
  add unagreed scope.

### Iteration checklist

- [ ] Feedback captured specifically and prioritized
- [ ] Fixes made at the right layer
- [ ] Affected journeys re-tested after fixes
- [ ] Changelog/checkpoint updated

---

## Output format

For a build task, deliver in this order:

1. **Brief summary** — product, users, main action, assumptions/defaults.
2. **Plan** — MVP scope, journeys, data sketch, success criteria.
3. **Design direction** — research notes, theme identity in one line,
   tokens/components summary, anti-slop decisions.
4. **The built product** — working flows, not mock screens.
5. **Test report** — what was tested and results; honest untested list.
6. **Handover** — live link, run instructions, what the owner must still
   provide, next steps (Next bucket).

For a review/fix task, deliver: findings grouped by phase (planning, UI,
flows, quality, testing), each with severity and the exact fix, then apply
fixes if asked.

---

## Worked example

**Brief**: "I need a website for my salon. Customers should book online."

**Plan (Phase 1)**
- Definition: a booking website for a single salon that lets customers
  reserve a service, stylist and time in under a minute.
- Main action: completed booking. Owner metric: bookings per week.
- MVP: services with prices/durations, stylist selection, date + available
  time slots, booking form with validation, confirmation screen, admin
  view of today's bookings, call/WhatsApp buttons.
- Next: reminders, online payment, loyalty offers. Later: multi-branch.
- Entities: Service (name, price, duration), Stylist, Booking (service,
  stylist, start time, customer name/phone, status).
- Success criteria: booking completable on a 360px phone in <60s; the same
  slot cannot be booked twice; admin sees new bookings immediately.

**Research (Phase 2)**
Salon/booking products lead with imagery, show services + prices early,
and keep Book/Call actions sticky. Patterns to use: service list → stylist
→ date strip → time-slot grid → details → confirmation. Identity chosen:
warm off-white background, deep ink text, one muted terracotta accent,
serif display headlines with clean sans body — distinct from a dashboard
or e-commerce look. Avoid: purple gradients, glass cards, emoji icons.

**Design system (Phases 3–4)**
Tokens defined once (colors with checked contrast, type scale, 4/8px
spacing, 8px radius, two shadow levels). Components: primary/secondary
buttons, service row, slot chip (available/selected/booked states),
inputs with error text, toast, empty state for "no slots today".
One icon set, consistent stroke. Passes the 5-second test: salon name,
services with prices, Book button visible without scrolling on mobile.

**Build (Phase 5)**
Latest stable stack fitted to need; availability computed from service
duration + existing bookings so double-booking is impossible, including
double-submit protection. Validation on name/phone; booked slots disabled
with reason; confirmation shows service, stylist, date/time and a
reference. Admin list updates counts when a booking is cancelled.
Mobile-first: no overflow at 360px, slot chips ≥44px, inputs ≥16px.

**Token plan (Phase 6)**
Plan agreed in one message; build split into focused tasks (data model →
service list → slot engine → booking form → admin view); project notes
file holds theme identity, entities and decisions; small fixes done as
edits, not regenerations; checkpoint after the slot engine works.

**Test (Phase 8)**
Build clean; full booking journey walked on mobile width; double-booking
attempt blocked; invalid phone rejected with inline error; cancelling a
booking frees the slot and updates admin count; reload persistence checked;
console clean. Honest limit stated: demo data in local storage — production
needs a database and reminder service.

**Handover (Phase 10)**
Live demo link, README with run steps and the production backend plan,
owner to provide real photos/prices/domain. Next bucket listed.

---

## Install

**Claude Code**
```bash
mkdir -p ~/.claude/skills
cp -r skills/professional-product-builder ~/.claude/skills/
```
Then ask for any website/app build; the skill's process applies. You can
also invoke it explicitly: "Use the professional-product-builder skill to
plan and build…".

**Antigravity**
Copy the `professional-product-builder` folder into your project's agent
skills directory (for example `.agent/skills/`), or paste this `SKILL.md`
into your agent rules/instructions file.

**Cursor**
Copy this `SKILL.md` into `.cursor/rules/` (e.g.
`.cursor/rules/professional-product-builder.md`) and reference it when
starting a build task.

**Windsurf**
Add this `SKILL.md` content to your Windsurf rules file and reference it
when starting a build task.

**Any AI chat**
Paste this file into the conversation, then describe your product. The
assistant will follow the process: plan first, then design, build, test.

---

## Honest limits

- This skill is a process, not magic: output quality still depends on the
  model, the brief, and real content (photos, prices, copy) you provide.
- It cannot verify live facts for you (real prices, availability, legal
  requirements, search rankings) — check those at the source.
- Demo-grade storage (local storage, seed data) is fine for prototypes;
  production products need a real backend, auth and backups. The skill
  makes you state which one you have, not pretend.
- Design research uses public category patterns; never copy another
  product's branding, copy or assets.
- Token savings come from planning and focused tasks; very large products
  still need to be built in stages with checkpoints.

---

*Part of the [ai-ide-skills](https://github.com/Zaidiqbalkhan/ai-ide-skills)
collection — free under the MIT license, with credit.*
