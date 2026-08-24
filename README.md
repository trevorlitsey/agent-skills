# agent-skills

Project-agnostic [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) for
Claude Code. Each one is a directory holding a `SKILL.md`; drop it where Claude Code looks
for skills and it becomes available as a slash command.

| Skill | What it does |
| --- | --- |
| [`test-and-show`](skills/test-and-show) | Exercises a work-in-progress branch against the running local app and hands back a self-contained HTML report — checks, verdicts, and screenshots proving it. |
| [`verify-test-plan`](skills/verify-test-plan) | Walks a pull request's `## Test plan` checklist against the local app before the PR is opened, checking off what passes and hard-stopping on any failure. |
| [`explain-diff`](skills/explain-diff) | Turns a diff, branch, or PR into a rich single-file HTML explanation — background, intuition, code walkthrough, and a quiz. |

## Install

Personal skills live in `~/.claude/skills/`. Clone once and symlink what you want, so a
`git pull` updates every machine's copy:

```bash
git clone https://github.com/trevorlitsey/agent-skills.git ~/code/agent-skills
ln -s ~/code/agent-skills/skills/test-and-show ~/.claude/skills/test-and-show
```

To scope a skill to one repository instead, put it under that repo's `.claude/skills/`.
Copy rather than symlink if teammates need it too.

Confirm it registered with `/skills` inside Claude Code, then invoke it as
`/test-and-show`.

## The project adapter

`test-and-show` and `verify-test-plan` both drive a real local app, so they need three
things a generic skill cannot know: how the app starts, how to authenticate against it, and
how to call its API.

They read `.claude/local-app.md` in the repository under test.
[`templates/local-app.md`](templates/local-app.md) is the template — copy it in and fill it
out:

```bash
mkdir -p .claude && cp ~/code/agent-skills/templates/local-app.md .claude/local-app.md
```

Every section is optional. Without the file the skills fall back to discovery — reading
`AGENTS.md`, `README.md`, `package.json` scripts, a `Makefile`, a `justfile`,
`docker-compose.yml` — and they say in their output which of the two they used, so you can
tell a grounded run from a guessed one.

The file is committed, so **put no credentials in it**. Name the `.env` key or the
password-manager entry the credentials come from instead.

The single most valuable thing to write there is the traps: the test account that fails a
gate and looks like a bug, the role behind forced SSO that cannot be scripted, the seeding
route that must not be used. Those are what an agent burns an hour rediscovering.

## Automatic invocation

Both app-driving skills are written to be invoked explicitly. If you want one to fire on
its own — `test-and-show` after every chunk of work, `verify-test-plan` as a pre-PR gate —
put that instruction in your own `CLAUDE.md` rather than editing the skill. The trigger is
a personal preference; the skill is shared. Each `SKILL.md` ends with wording you can lift.

## Conventions these skills share

- **Never claim what was not verified.** A check that could not be decided is reported as
  "could not verify" with a reason, never as a pass. "It runs in CI" is not evidence.
- **A failing check is a result, not a blocker.** On a work-in-progress branch it is the
  most valuable line in the report. It gets captured and reported, not retried until it
  passes by accident.
- **Read-only on source.** They test and report. They do not edit code, commit, push, or
  stage, stash, or reset a dirty tree to get a cleaner run.
- **Never type a password through browser automation.** Use a saved session state per role.
- **Never seed test data with raw SQL.** Use the API or the project's seeder, so records
  carry the side effects real ones have.
- **HTML output, not ASCII diagrams**, and every code block gets `<pre>` or
  `white-space: pre-wrap` — otherwise the browser collapses the newlines.

## License

MIT — see [LICENSE](LICENSE).
