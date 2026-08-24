# Local app

How to bring up, authenticate against, and call this project's app on a developer
machine. `test-and-show` and `verify-test-plan` read this file before they touch the
app, so anything written here saves the agent a discovery pass — and stops it guessing
an origin or a login that does not exist.

Copy this file to `.claude/local-app.md` in your repo and fill in the sections. Delete
what does not apply. Every section is optional; an absent section means "work it out".

---

## Start

The exact commands that bring the app up, and the order they run in. Say whether they
run in the foreground or the background, and how long a cold boot takes.

```bash
# example
npm run dev &          # web, ~20s to first serve
npm run dev:api &      # api, start this first if it prints an auth prompt
```

**Never use:** <commands that must not be run — a docker-compose target that fights the
host processes, a script that binds a port another developer owns.>

## Ready check

How to know the app is actually serving, rather than merely started.

```bash
curl -sf http://localhost:3000/health
```

## Origins

Where the app answers. If the ports are fixed, list them. If they are allocated per
worktree or per developer, give the command that reports them, and state plainly that
the origin must be derived rather than hardcoded.

```bash
# fixed
WEB_URL=http://localhost:3000
API_URL=http://localhost:4000
```

## Test accounts

Which roles exist, what each one can reach, and where the credentials come from — a
`.env` key, a password manager, a seeding script. **Do not write credentials into this
file**; it is committed.

| Role | Where it comes from | What it can do |
| --- | --- | --- |
| `user` | `.env` `TEST_USER_EMAIL` / `TEST_USER_PASSWORD` | ordinary end user |
| `admin` | `.env` `TEST_ADMIN_EMAIL` / `TEST_ADMIN_PASSWORD` | back-office screens |

**Known account traps:** <an account that fails a gate and looks like a bug — say so
here, it is the single most valuable line in this file.>

## Browser login

How a browser session is created **without typing a password through browser
automation**. Usually a script that drives the login once and saves a Playwright
`storageState` per role.

```bash
node scripts/dev-login.mjs <role>     # writes ~/.myapp-auth/<role>.json
```

```python
context = browser.new_context(storage_state="~/.myapp-auth/<role>.json")
```

If the session is held in `localStorage`, say so, and say which origin it is scoped to —
a state file saved against one origin does not authenticate another, and the failure is
silent.

**Roles that cannot be scripted:** <a role behind forced SSO, for instance. Say it here
so the agent stops instead of grinding.>

## API calls

How to call the API directly — the client, the authentication step, and one worked
example.

```bash
myapp-cli login
myapp-cli users get --id=123
```

## Test data

How to seed prerequisites. State the allowed route and the forbidden one.

```bash
npm run seed
```

**Never seed with raw SQL `INSERT`/`UPDATE`.** Use the API or the seeding script, so the
records carry the side effects real records have.

## Running specs

The command per suite, and any suite that genuinely cannot run on a developer machine —
with the reason.

```bash
npm test -- <path>
npm run test:e2e -- <path>
```
