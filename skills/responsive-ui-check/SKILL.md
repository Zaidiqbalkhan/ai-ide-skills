---
name: responsive-ui-check
description: Check any website or web app layout on mobile, tablet and desktop for overflow, broken navigation, small tap targets, unreadable text and other responsive problems, then return prioritised fixes with exact CSS. Use before launch, after a redesign, or when users report the site looks broken on their phone.
---

# Responsive UI Check

Most visitors arrive on a phone, and most layout bugs hide there: a headline pushing the page sideways, a button too small to tap, a table that breaks the whole screen. This skill checks a website at real device widths and returns fixes in priority order, with the exact CSS to apply, not vague advice like "make it responsive".

## When to use this skill
- Before launching a new website or web app, or after any redesign.
- A client or user says the site looks broken, zoomed, or hard to tap on their phone.
- After adding a new section, table, pricing grid, dashboard or form.
- When a design looks perfect on desktop but nobody has checked it at 360px.

## Inputs to collect first
Ask for, or detect from the project: the live URL or local project files, the pages that matter most (home, pricing, booking/contact, dashboard), and any device or browser where a problem was reported. If you cannot render the page, audit the HTML/CSS you can see and say clearly what still needs a real-device check. Never claim you tested a width you did not test.

## Check process (follow in order)

### 1. Test at real widths
Check every important page at 360px (small phone), 390-430px (large phone), 768px (tablet) and 1280px+ (desktop). At each width look for: horizontal scrolling, content cut off at the edge, overlapping elements, and empty gaps where a section collapsed. Note the exact width where each problem starts.

### 2. Viewport and scaling
- `<meta name="viewport" content="width=device-width, initial-scale=1">` present on every page.
- Text readable without pinch-zoom: body text at least 16px on mobile.
- Form inputs at least 16px font size, so iOS does not auto-zoom when a field is tapped.
- The page still works at 200% browser zoom and with larger system text.

### 3. Layout and overflow
- No fixed pixel widths wider than the screen (a 1100px container must become fluid: `width:100%; max-width:1100px`).
- Images and video fluid: `max-width:100%; height:auto`, never a fixed width that overflows.
- Long words, URLs and headlines wrap instead of pushing the page sideways; no `white-space:nowrap` on headings that can overflow.
- Grids collapse to fewer columns on mobile (for example 3 columns to 1) with readable spacing, not squeezed mini-columns.
- Tables either stack, shrink sensibly, or sit inside a horizontally scrollable wrapper — never break the page width.

### 4. Navigation and tap targets
- Mobile navigation is reachable and usable: menu button visible, opens and closes reliably, links easy to tap.
- Every button and link has a tap target of at least 44x44px with space between neighbouring targets.
- The main call to action (book, buy, contact) is visible without hunting, ideally reachable with one thumb.
- Nothing important is hover-only; every hover action has a tap equivalent.

### 5. Forms and interactive elements
- Labels stay attached to their fields at every width; placeholders are not the only label.
- Correct input types (`tel`, `email`, `date`) so phones show the right keyboard.
- Error messages appear next to the field and do not shift the layout off-screen.
- Modals, drawers and dropdowns fit inside a 360px screen and can be closed with a thumb.

### 6. Images, media and performance on mobile
- Hero images sized for mobile, not a 2 MB desktop image shrunk by CSS.
- No layout shift while images and fonts load: width/height or aspect-ratio reserved.
- Background images do not hide text or crop the subject's face/product on narrow screens.

### 7. Desktop sanity check
- Content does not stretch edge to edge on wide screens; a sensible max-width keeps lines readable.
- Hover states, focus states and keyboard navigation all work.
- Nothing that was hidden on mobile is accidentally missing on desktop (or the reverse).

## Output format (always use this structure)
1. **Verdict** — 2-3 sentences: does the site work on a phone today, and what is the single worst problem?
2. **Critical fixes** — problems that break the page or block the main action, each with the page, the width where it happens, the evidence, and the exact CSS/markup fix.
3. **Important improvements** — ranked by likely user impact.
4. **Nice to have** — polish items.
5. **Checklist table** — every area above marked Pass / Fix / Not checked, with the widths actually tested.
6. **What I could not check** — real devices, browsers or logged-in pages you had no access to, stated honestly. Never invent test results.

## Rules
- Evidence over opinion: name the element, the width and what actually happens ("the 1100px .wrap causes horizontal scroll at 360px"), then give the fix.
- Fix the cause, not the symptom: `overflow-x:hidden` on body is a last resort, not the fix for a too-wide element.
- Prioritise ruthlessly: the broken booking button on mobile matters more than 20 spacing nits.
- Keep the site's design language: fixes should look like the site, not a redesign.
- Test the fix at the same widths before calling it done, and say which widths you re-checked.

## Example
Input: a salon booking page, checked at 360px, 768px and 1280px.
Findings (abridged): No viewport meta tag, so phones render the desktop layout shrunk (Critical). `.wrap{width:1100px}` causes horizontal scroll at 360px and 768px (Critical). Book button is 32px tall, below the 44px tap target (Important). Phone input font is 13px, so iOS zooms on tap (Important). Hero image fixed at 900px wide (Critical).
Fixes delivered: viewport meta tag; `.wrap{width:100%;max-width:1100px;padding-inline:16px}`; `.cta{min-height:44px;padding:12px 20px}`; `input{font-size:16px}`; `img{max-width:100%;height:auto}`.
Verdict: the page cannot be used comfortably on a phone today; the viewport tag and fluid container fix most of it in two lines.

## Install
- **Claude Code:** save this file as `.claude/skills/responsive-ui-check/SKILL.md` in your project (or `~/.claude/skills/responsive-ui-check/SKILL.md` for all projects), then ask: "Use the responsive-ui-check skill on https://your-site.com".
- **Cursor:** save as `.cursor/rules/responsive-ui-check.md` in your project, then reference it in chat with `@responsive-ui-check`.
- **Antigravity:** save as `.agent/skills/responsive-ui-check/SKILL.md` in your workspace and invoke it by name in the agent panel.
- **Windsurf:** save the content as a rule in `.windsurf/rules/responsive-ui-check.md`, then ask Cascade to run the check on your URL.
- **Any other AI IDE:** paste this file into the chat and say "Follow this skill and check https://your-site.com at mobile, tablet and desktop widths".

## License
MIT. Use it freely with credit to Zaid Iqbal Khan.
