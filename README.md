# AI IDE Skills

Free, practical skills you can install in your AI IDE — **Antigravity, Claude Code, Cursor, Windsurf, Copilot** and any agent that reads Markdown instructions.

A new useful skill is added here regularly. Each skill is a single `SKILL.md` file with clear steps, checklists and output formats, so your AI assistant stops guessing and follows a proven process.

## Skills

| Skill | What it does |
| --- | --- |
| [client-website-builder](skills/client-website-builder/SKILL.md) | Turns a vague client request ("make me a website") into a complete, professional website plan and build: brief, pages, sections, copy, SEO basics and a launch checklist. |

| [website-seo-audit](skills/website-seo-audit/SKILL.md) | Audits any website for the SEO problems that stop it showing on Google — indexability, titles, meta descriptions, headings, speed, mobile and trust signals — and returns prioritised fixes with the exact rewritten text. |

| [responsive-ui-check](skills/responsive-ui-check/SKILL.md) | Checks any website at real phone, tablet and desktop widths for overflow, broken navigation, small tap targets and unreadable text, and returns prioritised fixes with the exact CSS. |

## How to install

**Claude Code**
```bash
mkdir -p ~/.claude/skills
cp -r skills/<skill-name> ~/.claude/skills/   # e.g. skills/website-seo-audit
```

**Antigravity / other agent IDEs**
Copy the skill folder into your project's agent skills/rules directory (for example `.agent/skills/`), or paste the `SKILL.md` content into your agent's rules/instructions file.

**Cursor / Windsurf**
Copy the `SKILL.md` content into `.cursor/rules/` (Cursor) or your Windsurf rules file, and reference it when you start a task.

**Any AI chat**
Paste the `SKILL.md` into the conversation and describe your task. The assistant will follow the skill's process.

## Why

Most people use AI IDEs with one-line prompts and get generic results. A good skill gives the agent a process: what to ask, what to check, and what "done" looks like. That is the difference between AI slop and professional work.

---

Built by [Zaid Iqbal Khan](https://github.com/Zaidiqbalkhan) — I build any type of website & web app, in any technology you need.
Portfolio: https://zaidiqbalkhan.netlify.app/ · LinkedIn: https://www.linkedin.com/in/zaid-iqbal-khan/

⭐ Star this repo to follow new skills. Issues and skill requests are welcome.
