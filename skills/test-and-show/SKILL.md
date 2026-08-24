---
name: test-and-show
description: Test a work-in-progress branch against the running local app, capture screenshots along the way, and hand back a self-contained HTML report of what was exercised and what the result was. Use when the user says "/test-and-show", "test this and show me", "screenshot the flow and write it up", or wants visual proof that a change works rather than a text summary.
---

# Test and Show

Exercise the thing under test against the **local** app, capture evidence as you go, then
publish a single self-contained HTML document that shows what was tested, what happened,
and screenshots proving it.

## When this runs

Explicitly on `/test-and-show`. It also pairs well with a standing instruction to run it
after each chunk of work on a branch — see [Wiring it to run
automatically](#wiring-it-to-run-automatically) at the end.

The point of running here rather than at pull-request time: verification that lives inside
the PR flow gets reached late or not at all. Landing a report when the work lands is the
whole idea.

## This is a WIP tool, not a gate

The normal use is a **half-finished branch on a local machine**: uncommitted, unpushed, no
PR, possibly no ticket. Assume nothing is polished. That means:

- **A failing check is a useful result, not a blocker.** Report it and keep going through
  the remaining checks — there is nothing to gate here. Only stop early if a failure makes
  the rest of the run physically impossible (the app will not boot, login is broken), and
  say which checks that cost.
- **Distinguish "broken" from "not built yet."** A flow that dead-ends because the code
  is not written is `not implemented` — a third category, not a failure. Do not dress up an
  unbuilt path as a bug.
- **Do not require a clean tree, a commit, a pushed branch, a PR, or a ticket.** Never
  stage, commit, stash, or reset anything to make testing easier.

## Work where the branch's code is

If the project uses git worktrees, the code under test is in the worktree, not the main
checkout — `cd` into it and stay there. Every command below runs from there, because tool
state (an allocated port, a dev server, a cached build) is usually keyed on the directory.

Derive a **branch slug** for the report filename: the branch name with any owner prefix
dropped and `/` replaced by `-`. `alex/PROJ-1234/add-auth` becomes `PROJ-1234-add-auth`.

## Read the project adapter first

Before touching the app, read `.claude/local-app.md` if the repo has one. It records how
this project starts, authenticates, seeds, and gets called — see
[`templates/local-app.md`](../../templates/local-app.md) for the shape. It is the fastest
way to avoid guessing an origin or a login that does not exist.

If there is no adapter, discover instead, and prefer evidence over assumption:

- `AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md` for the documented way in.
- `package.json` scripts, `Makefile`, `justfile`, `Procfile`, `docker-compose.yml` for the
  actual commands.
- `.env.example` for what configuration the app expects.

Say in the report which of the two you used. A run built on guesses is worth less than a
run built on the adapter, and the reader should be able to tell them apart.

## Scope

`$ARGUMENTS` names what to test. If empty, derive it from the working tree — and include
uncommitted work, which on a WIP branch is usually the whole point:

```bash
git status --short
git diff                     # unstaged
git diff --cached            # staged
git diff origin/main...HEAD  # committed on this branch, if it has any
```

Build the check list from the user-facing behavior in that combined diff. If the branch
carries a ticket key *and* the ticket is worth consulting, pull the acceptance criteria —
but that is optional here, not a prerequisite.

Never widen beyond what was asked. Never narrow it either — if part of the scope cannot be
exercised locally, still test everything else and say plainly in the report what was left
out and why.

## 1. Plan the checks first

Write out the list of concrete checks before touching the browser. Each check is one row
in the final report and needs: what is being verified, the role that does it, and how the
outcome is observed. Pick a strategy per check:

- **UI check** (someone sees or does something) → drive the real flow in the browser.
  Screenshot the visible outcome.
- **API check** (status code, response shape, sort order, a new field, authorization
  behavior) → call the local API directly. Evidence is the request line plus the response
  body. No browser.
- **Setup-then-verify** → seed prerequisites **through the API or the project's seeding
  script**, never raw SQL, then verify via UI or API.
- **Spec check** (behavior is only observable through a test) → actually run the spec and
  paste its output. A green spec that contains no assertion touching the changed code is
  **not** evidence — say so rather than claiming coverage. "Runs in CI" is never evidence.

## 2. Bring up the app

Follow the adapter's **Start** and **Ready check** sections. Two rules hold whatever the
project:

- **Start it in the background and wait until it actually serves.** "The process started"
  is not "the app answers". Poll the ready check until it passes, with a timeout, and say
  in the report if you gave up waiting.
- **Derive the origins; never hardcode one.** If the project allocates ports per worktree
  or per developer, ask it which ones it gave you. Hitting a stale origin serves you
  somebody else's build and nothing on screen says so — it is the most expensive mistake
  available here, because everything downstream looks like it worked.

If the app is already up, leave it up. Rebooting a healthy stack costs minutes and buys
nothing.

## 3. Authenticate

Take the roles and their credential source from the adapter's **Test accounts** section.

**Never type a password into a login form through browser automation.** Use the project's
saved-session helper, which drives the login once and writes a Playwright `storageState`
per role. Then start the browser already logged in:

```python
context = browser.new_context(storage_state="<path to the saved state file>")
```

If the project has no such helper, say so in the report and treat the affected checks as
**could not verify** rather than improvising a password entry.

Two failure modes worth knowing, because both fail silently and land you on a sign-in page
that looks like a bug in the feature:

- A session held in `localStorage` is scoped to **one origin**. A state file saved against
  one host or port does not authenticate another.
- Saved sessions expire. Refresh the state file before concluding the feature is broken.

## 4. Run the checks and capture evidence

For each check, record: the steps taken, the observed result, a verdict
(**pass / fail / not implemented / could not verify**), and the evidence.

Screenshots: the Playwright MCP server writes into `<repo>/.playwright-mcp/`. Copy each
out to a temporary directory before referencing it. Note that macOS-originated filenames
hide a U+202F before AM/PM — **glob for them, do not quote them literally**. Capture the
*state that proves the check*, not a generic page shot: the row that now sorts first, the
badge that says "Pending", the empty state.

Mutating local test data is fine if the project can reseed it. Confirm that from the
adapter before relying on it.

Report what actually happened. If a check fails, that is the result — do not retry until it
passes by accident, and do not soften it. On a WIP branch a fail is the most valuable row
in the report: capture a screenshot of the broken state, note the console error and any
failing request, and move on to the next check.

Where the failure has an obvious cause in the diff you just read, add one line naming the
suspect file and line. Do not fix it — this skill does not edit source.

## 5. Write the HTML report

One **self-contained** file — inline CSS and JavaScript, screenshots embedded as base64
`data:` URIs so the document survives the temporary directory being cleaned and can be sent
to someone. Downscale a large screenshot before embedding it (`sips -Z 1600 <file>` on
macOS, `convert <file> -resize 1600x <file>` elsewhere); keep the whole file under ~15MB.

Also leave the **raw image files** next to it in `/tmp/YYYY-MM-DD-test-<branch-slug>/`. A
PR flow that uploads real files to an image host cannot use a `data:` URI.

Path: outside the repo, filename starting with today's date so files sort by time, and
**keyed to the branch** so re-running lands on the same file —
`/tmp/YYYY-MM-DD-test-<branch-slug>.html`. Overwriting is the intent: a WIP branch gets
tested repeatedly, and a browser tab left open on that path just needs a refresh. Say in
chat when you overwrote a previous run.

Structure:

- **Header** — what was tested, branch plus whether the tree was dirty at test time (WIP
  runs usually are, and it matters for reproducing), the origins used, the roles logged in
  as, whether an adapter was found, and a timestamp.
- **Verdict banner** — counts of pass / fail / not-implemented / could-not-verify, and a
  plain one-sentence bottom line. Green only when nothing failed. On a WIP branch "3 pass,
  1 fail, 2 not built yet" is a perfectly good headline — write it that way rather than
  reaching for an overall pass/fail.
- **Check table** — one row per check: name, strategy (UI/API/spec), role, verdict. Each
  row links to its detail section. Sort failures to the top; that is what gets read first.
- **Detail per check** — the steps as a numbered list, the observed result in prose, then
  the evidence: screenshot (click to open full size in a new tab), or the request and
  response body in a `<pre>`, or the spec command and its output. For a failure, also
  include the console and network error and the suspected file and line if you have one.
- **Not verified / not built** — anything left out, each with a one-line reason. Keep three
  reasons distinct: *not implemented yet* (WIP, expected), *impossible locally* (external
  webhook, production-only configuration, flag off), and *tried and failed*.

Styling: readable long page with a sticky table of contents; responsive enough to read on
a phone. Color the verdicts consistently and never rely on color alone — pair it with a
label. Any code block must use `<pre>`, or if a styled `div`, it **must** carry
`white-space: pre-wrap` — otherwise the browser collapses every newline. Scan the source
for that before saving. Screenshots get `max-width: 100%` and a caption saying what the
reader is looking at. No ASCII diagrams — use HTML.

## 6. Hand it over

Open the report and print the path:

```bash
open "/tmp/YYYY-MM-DD-test-<branch-slug>.html"      # xdg-open on Linux
```

Then in chat, give the one-line verdict and the `file://` link — not a rehash of the
document. If anything failed, lead with that. When this ran automatically after a chunk of
work, that link *is* the report on the work — do not also write a prose walkthrough of what
you built.

**Leave the app running.** A WIP run is nearly always followed by a fix and another run,
and a cold boot costs real time. Shut down only if asked, or if this run was clearly the
last thing on the branch.

## Guardrails

- Read-only on source. This skill tests and reports; it does not edit code, commit, or push
  — and never stages, stashes, or resets a dirty tree to get a cleaner test.
- Never seed data with raw SQL `INSERT`/`UPDATE`. Use the API or the project's seeder.
- No unverified claims anywhere in the report. If you could not decisively pass or fail a
  check, it is **could not verify** with a reason, not a pass.
- Fixing what you find is a separate ask. Report the failure, name the suspect line, stop
  there.
- Do not trigger JavaScript `alert`/`confirm` dialogs in the browser — they wedge the
  automation.
- If browser automation fails two or three times on the same action, stop and ask rather
  than grinding.

## Wiring it to run automatically

To have this run after each chunk of work rather than only on request, put an instruction
in your own `CLAUDE.md` — it does not belong in the skill, because the trigger is a
personal preference and the skill is shared. Something like:

> After finishing a chunk of code work on a branch — a feature implemented, a bug fixed, a
> behavior changed — automatically invoke the `test-and-show` skill against the local app
> and give me the HTML report. Do not ask for permission. Skip it, with one line saying so
> and why, when: no code changed; nothing observable changed (a pure refactor, comments,
> types, lint or configuration, a rename with identical behavior — run the automated tests
> instead); or the change is only reachable in a deployed environment. Do not re-run it for
> a trivial follow-up edit — one report per meaningful chunk.
