# AI IDE Skills

Free, practical skills you can install in your AI IDE — **Antigravity, Claude Code, Cursor, Windsurf, Copilot** and any agent that reads Markdown instructions.

Most people use AI IDEs with one-line prompts and get generic results: purple gradients, glass cards, emoji icons, static screens, and endless regenerations that burn tokens. A good skill gives the agent a proven process — what to plan, what to check, and what "done" looks like. That is the difference between AI slop and professional work.

Every skill here is a complete solution, not a name-only prompt: when to use it, inputs to collect, a step-by-step process, checklists, a defined output format, a worked example, install instructions, and honest limits. Each skill is tested on a sample case before it is added.

## ⭐ Start here — the flagship skill

### [professional-product-builder](skills/professional-product-builder/SKILL.md)

**One skill that contains the complete development process.** Install this one skill and your AI IDE gets everything needed to build professional products:

- **Product planning** — goal, users, MVP vs later, journeys, data model, success criteria, before any code
- **Design research** — study the category first, so every product gets its own identity instead of a recolored template
- **Clean UI, zero AI slop** — banned generic defaults (gradients, glass, glow, emoji icons), real hierarchy, consistent icons, deliberate typography
- **Design systems** — color/type/spacing tokens, components with all states (hover, focus, empty, error, loading)
- **Building websites AND apps** — stack choice, architecture, working flows not static screens, validation, persistence, mobile-first
- **Token utilization** — plan first, small focused tasks, reuse context, checkpoint notes, edit instead of regenerating
- **Code quality & security basics** — structure, naming, no dead code, no secrets in code, accessibility
- **Testing & verification** — build, real user flows, mobile overflow, console errors, honest limits
- **SEO, deployment & handover** — live demo, README, run instructions, license clarity
- **Iteration** — take feedback, fix at the right layer, re-test, changelog

Works for any type of website or web app — booking systems, dashboards, stores, portfolios, client sites — in any technology.

## Starter kit — copy-paste templates

Templates that pair with the flagship skill — copy one, fill it in, hand it to your AI IDE. Full guide: [starter-kit/README.md](starter-kit/README.md)

- [Product brief](starter-kit/templates/product-brief.md) — goal, users, MVP scope and success criteria before any code.
- [Design direction](starter-kit/templates/design-direction.md) — category research, palette, typography and anti-slop rules for one product.
- [Token checkpoint](starter-kit/templates/token-checkpoint.md) — session notes so long builds don't burn tokens re-explaining context.
- [Launch checklist](starter-kit/templates/launch-checklist.md) — testing, SEO, deployment and handover checks before you ship.
- [Filled example](starter-kit/examples/clinic-booking-brief.md) — a complete product brief for a clinic booking site, filled in end to end.

## Focused companion skills

Deep, single-purpose skills that pair with the flagship:

| Skill | What it does |
| --- | --- |
| [client-website-builder](skills/client-website-builder/SKILL.md) | Turns a vague client request ("make me a website") into a complete, professional website: brief, pages, sections, copy, SEO basics and a launch checklist. |
| [website-seo-audit](skills/website-seo-audit/SKILL.md) | Audits any website for the SEO problems that stop it showing on Google — indexability, titles, meta descriptions, headings, speed, mobile and trust signals — and returns prioritised fixes with the exact rewritten text. |
| [responsive-ui-check](skills/responsive-ui-check/SKILL.md) | Checks any website at real phone, tablet and desktop widths for overflow, broken navigation, small tap targets and unreadable text, and returns prioritised fixes with the exact CSS. |

## How to install

**Claude Code**
```bash
mkdir -p ~/.claude/skills
cp -r skills/professional-product-builder ~/.claude/skills/
```

**Antigravity**
Copy the skill folder into your project's agent skills directory (for example `.agent/skills/`), or paste the `SKILL.md` content into your agent's rules/instructions file.

**Cursor / Windsurf**
Copy the `SKILL.md` content into `.cursor/rules/` (Cursor) or your Windsurf rules file, and reference it when you start a task.

**Any AI chat**
Paste the `SKILL.md` into the conversation and describe your task. The assistant will follow the skill's process.

## Why install these?

- **Process over guessing** — the agent plans, researches and checks instead of improvising generic output.
- **Professional look by default** — anti-AI-slop rules and a design system in every build.
- **Tokens spent wisely** — planning, focused tasks and checkpoints instead of regenerating whole files.
- **Defined output** — you know exactly what you will get: plan, design direction, working product, test report, handover.
- **Honest by design** — skills flag what they cannot verify instead of inventing reviews, prices or results.
- **Tested before upload** — every skill is run on a sample case first; gaps found in testing are fixed in the skill.

## Roadmap

The flagship skill keeps growing: deeper modules are planned inside it (for example API design, database schema design, payments, and testing strategy), and focused companions are added when a topic deserves its own deep skill. Requests are welcome via issues; nothing is promised until it is tested and uploaded.

## License

MIT — free to use with credit. See [LICENSE](LICENSE).

---

Built by [Zaid Iqbal Khan](https://github.com/Zaidiqbalkhan) — I build any type of website & web app, in any technology you need.
Portfolio: https://zaidiqbalkhan.netlify.app/ · LinkedIn: https://www.linkedin.com/in/zaid-iqbal-khan/

⭐ Star this repo to follow new skills. Issues and skill requests are welcome.
