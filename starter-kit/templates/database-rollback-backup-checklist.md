# Database Rollback & Backup Checklist

One missing `WHERE` clause can empty a production table in a second.
This checklist is the way back — run through it before any production
`DELETE`, `UPDATE`, or schema migration.

## Before you run it

- [ ] **Never `DELETE`/`UPDATE` directly on production** without a reviewed
      script. Write the statement in a file, read it twice, then run it.
- [ ] **`SELECT` first.** Run the same `WHERE` clause as a `SELECT COUNT(*)`
      and confirm the row count is what you expect to touch.
- [ ] **Check the environment.** Confirm the host/database name in your
      connection string is really the one you mean — staging and production
      tabs look identical at 2 a.m.
- [ ] **Wrap it in a transaction** where your database supports it
      (`BEGIN;` … check the result … `COMMIT;` or `ROLLBACK;`), so a wrong
      result can be undone before it is final.
- [ ] **Take a backup first** — and know the exact restore command before
      you need it, not during the incident.
- [ ] **Tested backups, not just taken backups.** A backup you have never
      restored is a hope, not a backup. Restore into a scratch database on
      a schedule and verify row counts.
- [ ] **Check migrations before running them.** Scan for `DROP`, `TRUNCATE`,
      `DELETE`/`UPDATE` without `WHERE`, `NOT NULL` without a default, and
      index creation without `CONCURRENTLY` on large tables.
- [ ] **Set a lock timeout** (`SET lock_timeout = '5s';` in PostgreSQL) so a
      migration fails fast instead of queueing behind — and blocking — live
      traffic.

## If it already happened

1. **Stop writes if you can** (maintenance mode / revoke write access) so the
   damage does not grow while you recover.
2. **Do not run more "fix" queries from memory.** Note the exact statement,
   time, and affected tables first.
3. **Restore from the latest verified backup** to a point before the
   statement, or roll back the transaction if it is still open.
4. **Verify before reopening:** row counts, a few known records, and the
   app's critical flows (login, checkout, search).
5. **Write the post-mortem while it is fresh:** what ran, why the guardrails
   missed it, and which checklist item gets added so it cannot repeat.

## The one-line version

Mistakes happen. Disasters happen when there is no way back.

---

Part of the [professional-product-builder](https://github.com/Zaidiqbalkhan/ai-ide-skills)
starter kit by [Zaid Iqbal Khan](https://zaidiqbalkhan.netlify.app/).
