---
name: verify-test-plan
description: Before opening a pull request, walk the PR's `## Test plan` checklist against the local app — driving UI items in the browser and verifying backend items against the local API — checking off what passes and hard-stopping on any failure. Use when the user says "/verify-test-plan", asks to verify a test plan before opening a PR, or wants the checklist actually exercised rather than asserted.
---

# Verify Test Plan

Walk the drafted `## Test plan` checklist against the **local** app before the pull request
is created, so every box is actually exercised rather than asserted.

The natural place for this is as a gate inside a PR-creation flow: the body and test plan
are drafted, this skill verifies them locally, and only then does `gh pr create` run. It
also runs standalone against any drafted body.

## Procedure

### 1. Locate the test plan

Read the `## Test plan` checklist from the draft PR body you were handed. Collect items
matching `^\s*-\s*\[[ x]\]`. Skip items already `[x]`. If there is **no** test plan yet,
draft one from the branch diff (`git diff origin/main...HEAD`) and the ticket's acceptance
criteria first, then verify that.

### 2. Bring up the app and authenticate

Read `.claude/local-app.md` if the repo has one — it records how this project starts,
authenticates, seeds, and gets called. See
[`templates/local-app.md`](../../templates/local-app.md) for the shape. Without an adapter,
discover from `AGENTS.md` / `CLAUDE.md` / `README.md`, then from `package.json` scripts, a
`Makefile`, a `justfile`, or `docker-compose.yml`.

Two rules hold whatever the project:

- **Start it in the background and wait until it actually serves.** "The process started"
  is not "the app answers". Poll a ready check until it passes.
- **Derive the origins; never hardcode one.** If ports are allocated per worktree or per
  developer, ask the project which ones it gave you. A stale origin serves you another
  branch's build and nothing on screen says so.

Take roles and their credential source from the adapter's **Test accounts** section. Then
authenticate the browser **without typing the password into the login form** — use the
project's saved-session helper, which drives the login once and writes a Playwright
`storageState` per role:

```python
context = browser.new_context(storage_state="<path to the saved state file>")
```

A session held in `localStorage` is scoped to **one origin**, so it must be created against
the origin you are testing; a state file from a different host or port silently lands you
on the sign-in page. Saved sessions also expire — refresh before concluding a feature is
broken. If the project has no such helper, treat the affected items as **could not
verify** rather than improvising password entry.

For API items, call the API base URL you derived, not a default one.

### 3. Pick a strategy per item

Read each item's text alongside the diff and choose:

- **UI-verifiable** (someone sees or does something in the app) → drive the real flow in
  the browser. Authenticate with the saved session from step 2, perform the steps, assert
  the visible outcome, capture a screenshot.
- **API-verifiable** (status codes, response shape or sort order, a new field,
  authorization behavior — backend-only stories) → hit the **local API directly**, assert
  status and body. No browser.
- **Setup-then-verify** → seed prerequisites through the **API or the project's seeding
  script** (never raw SQL `INSERT`/`UPDATE`), then verify via UI or API as fits.
- **Test-suite items** (the line cites a spec by name, or says "unit / e2e / integration
  tests cover this") → **run the named spec locally and confirm it passes.** Two hard
  rules:
  - **Confirm the coverage claim before trusting it.** If the line asserts an *existing*
    spec covers the change, open that spec and grep it for the changed behavior — the new
    listener, event, field, or code path. A spec that contains **no assertion exercising
    the new code is not coverage**, even if it lives in the same module and passes green.
    In that case the claim is false: either add a case that exercises the new behavior and
    run it, or rewrite the line to state honestly what *is* covered (for example "covered
    by unit spec X only; no e2e added").
  - **"Needs a test database" or "runs in CI" is NOT a reason to defer.** If CI can run the
    spec, so can you — find the local test-database setup and use it. A backend spec that
    CI runs is a must-run here.
- **Not locally verifiable** (external webhooks, production-only configuration, feature
  flags off locally, infrastructure you cannot reach) → leave unchecked, record a one-line
  reason. This category is for things that are *impossible* to exercise locally — **never**
  for a test that merely "runs in CI" or "needs a database"; those are must-run.

Backend-only diffs lean API; frontend and UX diffs lean browser.

### 4. Screenshots for UI items

The Playwright MCP server writes into `<repo>/.playwright-mcp/`. Copy each out to a
temporary directory and reference it with a `file://` link. Note that macOS-originated
screenshot filenames contain a U+202F before AM/PM — glob for them, do not quote them
literally.

### 5. Check off and report

For each verified item, flip `- [ ]` to `- [x]` in the draft body, preserving the exact
text after the checkbox. **Never** flip `[x]` back to `[ ]`, and never edit any line
outside the test-plan checkboxes. Print a compact summary:

```
Test plan verification — <branch> @ <short-sha>
PASS    (N): <item> — <screenshot path | response snippet>
FAIL    (N): <item> — <one-line reason + evidence>
SKIPPED (N): <item> — <why not locally verifiable>
```

### 6. Gate the pull request

- All verifiable items passed → hand the checked-off body back; the PR flow proceeds to
  `gh pr create`.
- Any item **failed** → **hard-stop**. Show the failures and evidence, do **not** create
  the PR, and wait for the user to fix the issue or explicitly say "go anyway".
- Items only marked **skipped** (not failed) do not block — note them and proceed.
- **A test-suite item is a hard-stop, not a skip, unless it was actually run** — or its
  coverage claim was confirmed by inspecting the spec (see step 3). Never let a line
  asserting test coverage reach the PR body on the strength of "runs in CI" alone: either
  it ran and passed here, or the claim was verified true against the spec, or the line is
  rewritten to say what genuinely holds. An unconfirmed coverage claim is a **failed**
  item, not a skipped one.

## Guardrails

- Read-only on the repo: this skill verifies behavior, it does not edit source, commit, or
  push. The only write is flipping verified test-plan checkboxes in the draft PR body.
- Mutating local test data is fine if the project can reseed it. Confirm that from the
  adapter before relying on it.
- If verification is ambiguous — you cannot decisively pass or fail an item — leave the box
  unchecked and report it as "could not verify" rather than guessing.
- Do not trigger JavaScript `alert`/`confirm` dialogs in the browser; they wedge the
  automation.

## Relationship to `test-and-show`

[`test-and-show`](../test-and-show/SKILL.md) runs *during* the work and produces an HTML
report of what was exercised. If a current report already exists for this branch, reuse it
for any test-plan item it already covers — cite the report rather than re-walking the flow
from scratch — and only exercise the items the report did not reach.

## Wiring it into a PR flow

To have this run automatically as a pre-PR gate, put the instruction in your own
`CLAUDE.md` rather than editing a shared PR skill:

> When running the PR-creation flow, after the PR body and `## Test plan` are drafted but
> **before** `gh pr create`, automatically invoke the `verify-test-plan` skill to walk the
> test plan locally. Only proceed to create the PR once verifiable items pass. If an item
> fails, hard-stop and wait for me to fix it or say "go anyway".
