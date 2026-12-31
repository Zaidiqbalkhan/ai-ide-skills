# "Works On My Machine" — Environment Debug Checklist

> The code is usually fine. The environment is not. Run this before you
> demo, deploy, or hand a project to a client.

## 1. Pin the runtime
- [ ] Runtime version pinned in the repo (`.nvmrc`, `engines`, `pyproject.toml`, `composer.json` platform, or equivalent)
- [ ] Lockfile committed (`package-lock.json`, `composer.lock`, `poetry.lock`, ...)
- [ ] Same major version locally, in CI, and in production

## 2. Document every variable
- [ ] `.env.example` lists every variable the app reads, with safe placeholder values
- [ ] App fails loudly at startup when a required variable is missing — not silently at runtime
- [ ] No real secrets in `.env.example`, git history, or screenshots

## 3. Kill hardcoded addresses
- [ ] No `localhost`, `127.0.0.1`, or local file paths in committed code
- [ ] API base URL, ports, and storage paths come from configuration
- [ ] CORS origins configured per environment, not copied from local

## 4. Database parity
- [ ] Migrations run as part of deploy, not by hand afterwards
- [ ] Seed data needed by the app is scripted, not "already in my local DB"
- [ ] Same database engine and major version everywhere

## 5. Filesystem traps
- [ ] File names referenced with exact case (`logo.png`, not `Logo.PNG`) — Linux servers are case-sensitive
- [ ] Upload/storage directories created by setup, not assumed to exist
- [ ] Line endings and executable bits survive a fresh clone

## 6. The clean-machine test
- [ ] Fresh clone in a clean folder/container, following only the README
- [ ] Install, configure from `.env.example`, migrate, seed, run — no undocumented steps
- [ ] Open it like the client would: first page, login, one core flow, one form submit

## When it still breaks: 5-minute triage
1. Read the actual error and status code — do not guess.
2. Diff the environments: runtime version, env vars, database state.
3. Check the last deploy actually ran migrations and rebuilt assets.
4. Reproduce in the clean environment before changing code.
5. Fix the environment definition, not just the server — so it never recurs.

## Copy-paste starter lines
```bash
node -v && cat .nvmrc            # runtime pinned? same version everywhere?
cp .env.example .env             # every variable documented, placeholders only
grep -rn "localhost" src/        # hardcoded addresses still hiding in code?
grep -rn "127.0.0.1" src/        # same check, numeric form
npx prisma migrate deploy        # migrations run on deploy (or: php artisan migrate --force)
docker compose up --build        # clean-machine test in one command
```

**One-line lesson:** ship the same environment everywhere, and "works on my machine" stops being a sentence you ever need to say.
