# Professional Product Builder — Starter Kit

Copy-paste templates that turn the [professional-product-builder](../skills/professional-product-builder/SKILL.md) skill into a repeatable workflow. Install the skill first, then copy the template you need into your project and fill it in with your AI IDE.

## Templates

| Template | Use it when |
| --- | --- |
| [Product brief](templates/product-brief.md) | Before any code — goal, users, MVP scope, journeys, data, success criteria |
| [Design direction](templates/design-direction.md) | After researching the category — identity, tokens, components, anti-slop checks |
| [Token checkpoint](templates/token-checkpoint.md) | During the build — keep context small, resume without regenerating |
| [Launch checklist](templates/launch-checklist.md) | Before sharing — flows, mobile, console, SEO, deploy, honest limits |
| [Database rollback & backup checklist](templates/database-rollback-backup-checklist.md) | Before any production DELETE, UPDATE or migration — SELECT first, transactions, tested backups, the way back |
| ["Works on my machine" environment checklist](templates/works-on-my-machine-checklist.md) | Before demo, deploy or client handover — pinned runtime, documented env vars, no hardcoded localhost, migrations in deploy, clean-machine test |

## Filled example

[examples/clinic-booking-brief.md](examples/clinic-booking-brief.md) shows the product brief completed for a fictional clinic booking product, so you can see the level of detail that gets professional output instead of generic screens.

## How to use

1. Copy a template into your project, for example `docs/product-brief.md`.
2. Ask your AI IDE to complete it with you using the professional-product-builder skill. Answer only what is missing; let the skill propose sensible defaults for the rest.
3. Keep the filled files in the repo. They become the shared memory for every later task, which is what stops the agent regenerating whole files and burning tokens.
4. Update the token checkpoint at the end of each work session.

## Honest limits

Templates do not replace testing. A filled brief is a plan, not proof — verify the built product as a new user, on a real phone width, before calling it done.
