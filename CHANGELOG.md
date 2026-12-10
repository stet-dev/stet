# Changelog

## 0.12.0 — 2026-12-10
Fewer false alarms, sharper real ones. A changed expectation or a new mock means much more when the code it concerns changed in the same pull request. Both rules were suggested by [Wei Bin](https://dev.to/visionwei), thank you.
- **Expected value changed next to the code it checks.** When a test's expected value changes in the same PR as the module it tests (`checkout.test.ts` and `checkout.ts`), it's a red flag: the test may have been updated to agree with the new code rather than for a real change. When the code didn't change, it's now a lower-risk note under *Worth a glance* (a notice, not a warning), so it no longer counts as a red flag.
- **New mock of a module this PR changed.** A test file that gains a `jest.mock()`, `vi.mock()`, `patch()` or `mocker.patch()` it didn't have before, for a module the same PR changed, is a red flag: the test can no longer see that change. Mocks the file already had, and new mocks of untouched modules, aren't flagged.

## 0.11.0 — 2026-12-10
More of the quiet ways a check gets weaker on the way to green. All of these are reported as red flags, on the exact line; none of them fails the build on its own.
- **The module under test is mocked.** A new `jest.mock()`, `vi.mock()`, `patch()` or `mocker.patch()` that targets the module the test file is testing (`checkout.test.ts` mocking `checkout`). Mocking a dependency is normal and isn't flagged. Rule suggested by [CatNight](https://dev.to/acatnigh), thank you.
- **Expected values changed.** The same assertion with a different expected value (`toBe('$19.99')` → `toBe('$1999.00')`, `assert total == 10` → `== 12`), and updated snapshot files. Often intended; also how a test starts agreeing with a bug, so a human should see each one.
- **0 tests ran.** A test command that exits 0 without running a single test (Jest, Vitest, node --test, Mocha, pytest, RSpec, unittest) now shows as a warning instead of a green tick.
- **Security checks suppressed.** `# nosec`, `nosemgrep`, `NOSONAR`, `gitleaks:allow`, `# noqa: S…`, CodeQL/LGTM, Checkov, tfsec and Trivy ignores.
- **Test run narrowed or allowed to fail.** `passWithNoTests`, `testPathIgnorePatterns`, `collect_ignore`, `--deselect`, pytest `addopts` filters, `continue-on-error: true` and `npm test || true`. Changes to jest/vitest/playwright/pytest/tox/conftest config are listed as sensitive files.
- Documentation files (`.md`, `.rst`, `.txt`) are no longer scanned for red flags.

## 0.10.0 — 2026-11-29
Stet shows up where reviewers already look.
- **Red flags on the exact line.** Each red flag now has its line number, and `stet report --annotate` prints them as GitHub annotations, so "assertion removed", "test skipped" or "type check switched off" appear on that line in the PR's *Files changed* tab. Breaks and out-of-scope files show as errors, sensitive files as notices.
- **A "Stet" check on every PR.** `stet report --summary-json <file>` writes a one-line result (for example *0 broken by this PR · 2 red flags*). stet-action v2 uses it to add a **Stet** check to the PR's checks list. `stet ci` now asks for `checks: write`; without it the comment still works.
- **Badge links to the 2-click install.** The "guarded by stet" badge now opens [getstet.dev/add](https://getstet.dev/add), and `stet ci` suggests `stet badge --add`.

## 0.9.1 — 2026-11-29
- Stet moved to its own GitHub organisation: [github.com/stet-dev](https://github.com/stet-dev). The Action is now `stet-dev/stet-action@v2`, and `stet ci` writes that. Old `shamazkhan/...` links and workflows keep working through GitHub's redirects.

## 0.9.0 — 2026-11-29
Every pull request becomes a Stet report.
- **`stet report`**: one Markdown report of a branch against its base, made for a PR comment. Scope and protected paths, locked behaviours compared with the base (*broken by this PR* vs *already failing on the base*, with the failing output), and **AI red flags** from the diff, no AI involved: test files deleted, assertions removed (counted before and after), tests skipped or focused with `.only`, type and lint checks switched off (`@ts-ignore`, `as any`, `eslint-disable`, `# type: ignore`, `# noqa`), and lockfile, CI workflow, migration and env-file changes. Exit 1 for problems; `--strict` also for warnings; `--out` writes the file.
- **Zero config.** Without `.stet/`, `stet report` builds a setup in memory from the same detection `stet init` uses (each test suite, "TypeScript compiles", venv-aware pytest), runs it on the PR and on the base, and writes nothing to the repo.
- **stet-action v2** posts the report as one sticky PR comment (updated on every push), installs dependencies from your lockfile, and works on repos with no Stet setup. `stet ci` now writes a v2 workflow with `pull-requests: write`.
- **MCP:** new `stet_report` tool, so agents can see the reviewer's report before they say they're done.

## 0.8.0 — 2026-11-28
From a tester's week on a FastAPI + Next.js repo with Claude Code.
- **Already broken on main, or broken by you?** When a lock fails, `stet check` re-runs it on `origin/main` in a temporary git worktree (sharing your `node_modules`, `.venv` and `.env` files). Failing there too: marked *already failing on main, not caused by this change*, and it doesn't fail your check. Passing there: *broken by this change*. `--no-baseline` skips it; `"failOnPreexisting": true` keeps old breaks failing.
- **Python locks without an active venv.** `stet init` locks `.venv/bin/python -m pytest -q` when the project has a `.venv` or `venv`. `stet lock suggest` fixes older `pytest -q` locks, and the new `stet lock cmd L1 "<command>"` changes any lock's command.
- **No more second `.stet/`.** If `origin/main` already has Stet, `stet init` stops and says to `git pull` instead (two separate inits are what made `git pull` fail). `init`, `ci` and `status` warn when `.gitignore` hides `.stet/` (CI then can't see scope or locks), and `status` reminds you to commit it once.
- **Scope set is harder to get wrong.** It warns when an `--allow` path matches no file and suggests the one you probably meant (`global.css` → `src/app/global.css`). Changes made before `scope set` are explained up front; `--include-current` counts them as part of the task.
- **The scope belongs to its branch.** On any other branch (main, a teammate's) guard and the commit hook only check protected paths and locks, so they stop blocking unrelated work.
- **PR format is opt-in.** `stet ci` no longer requires the `stet pr` description format; `stet ci --pr-format` turns it on. PR titles use the single commit's subject when it's descriptive, and `--title` sets one.

## 0.7.4 — 2026-11-27
- The anonymous usage question is now asked once to people who set up Stet before 0.7.3, on their next successful command at a terminal (not only on `stet init`). Default is still No. It is never asked inside a git hook, in CI, with `--json`, or by agents and the MCP server, and never again once answered. `stet telemetry on|off` changes the answer.

## 0.7.3 — 2026-11-22
From tester feedback.
- **TypeScript compiles, locked for you.** `stet init` now also locks a type check for each TypeScript project it finds (`npm run typecheck` if you have that script, else `npx tsc --noEmit`), so a type error that would only crash at runtime fails `stet check` instead. Already set up? `stet lock suggest` lists what you could lock; `--add` locks it.
- **Guard ignores generated files**: `*.tsbuildinfo`, `*.db`/`*.sqlite`, logs, `.DS_Store`, `__pycache__/`, `.next/`, `dist/`, `build/`, `coverage/` and similar, plus your own `ignore` globs. It shows how many it skipped. Protected paths are always checked; `"guardGenerated": true` checks everything.
- **Out of scope on purpose?** When guard (or the pre-commit hook) blocks out-of-scope files, it now prints the exact `stet scope add "<folders>"` command that would allow them.
- **Opt-in anonymous usage count.** `stet init` asks once (terminal only, default No). If you say yes, at most once a day Stet sends a random install ID, its version, the command name and your OS, nothing else. `stet telemetry on|off` changes it; `STET_TELEMETRY=0`, `DO_NOT_TRACK=1` and CI always turn it off.

## 0.7.2 — 2026-11-19
From tester feedback: agents overlooked the PR template and wrote their own descriptions.
- **`stet agent`** (or `stet init --agent`) installs a Claude Code hook in `.claude/settings.json`. Before Claude runs `gh pr create`, `gh pr edit --body…` or a GitHub MCP pull-request tool, Stet runs `stet pr lint` on the description. One that doesn't follow the repo's PR format is blocked, and Claude is told exactly what to run instead (`stet pr --create --what "…"`). It reads Claude's usual `--body "$(cat <<'EOF' … EOF)"` form and `--body-file`; `--fill`, `--web`, stdin and bodies built at run time are blocked because the format can't be checked. Editing a PR's title or labels is never blocked.
- The hook fails open: outside a Stet repo, or if anything goes wrong, it lets the command through. `stet agent --uninstall` removes it and keeps your other Claude Code settings.
- `stet status` shows whether the agent hook is on. AGENTS.md now also tells agents never to run `gh pr create` with a description they wrote. Guard ignores `.claude/settings.json`.

## 0.7.1 — 2026-11-18
- **`stet ci`** (or `stet init --ci`) writes `.github/workflows/stet.yml`: the Stet GitHub Action runs `stet guard`, `stet check` and the PR format check on every pull request, re-checking when the description is edited. It installs your dependencies first (npm, yarn, pnpm or pip, detected from your lockfile). `--no-pr-format` leaves the format check out; it never overwrites an existing workflow without `--force`.

## 0.7.0 — 2026-11-18
From tester feedback.
- **`stet scope add "<globs>"`** widens the open scope without resetting it: the task, base commit and carried files stay as they are. `stet scope remove` narrows it. Both show in `stet scope show`, and the PR text notes when the scope changed during the task.
- **Up-to-date remote base.** Stet now fetches the base branch (`origin/main` by default, or `baseBranch` in `.stet/config.json`) at most once a minute with a 10-second timeout. `stet scope set` and `stet guard` warn when your branch is behind it. `stet pr` compares with the merge base on the up-to-date remote by default, so the file list matches what the PR will show, and `--base main` uses `origin/main` when your local `main` is behind. Skip the network with `--no-fetch`, `STET_NO_FETCH=1` or `"fetch": false` in config. The pre-commit hook never fetches.
- **One PR format.** `stet pr --what "<1–2 sentences>"` fills in the only part a person or agent writes; everything else (changes, scope, locks, decisions) comes from git and Stet. `stet pr lint <file|->` fails a PR description with missing or reordered sections, an unwritten "What and why", a removed footer or hand-edited fact sections. `stet pr --create --what "…" [--draft]` pushes the branch and opens the PR with the GitHub CLI in that format. `stet pr template` writes `.stet/pr-template.md` so a team can set its own sections.
- AGENTS.md now tells agents to use `stet pr` and never write their own PR description. MCP: `stet_pr` takes `what`; new `stet_pr_lint` tool.

## 0.6.5 — 2026-11-15
- **Update notice.** Once a day, when you run Stet in a terminal, it checks npm for a newer release. If there is one, it says so, links to the changelog and asks "Update now? [y/N]". Answer N and it won't ask again for that version (one short reminder a day at most). Silent in CI, in the MCP server, with `--json`, or with `STET_NO_UPDATE_CHECK=1` / `NO_UPDATE_NOTIFIER=1`. Sends nothing about your code or repo.
- New `stet update [--yes]`: check now and install the latest release.
- `stet status` shows your version and whether a newer one is out.
- `stet init --mcp` now pins the MCP server to `stet-cli@latest`, so Claude Code and Cursor pick up new releases when they restart.

## 0.6.4 — 2026-11-15
- New `stet badge`: prints a "guarded by stet" README badge; `stet badge --add` inserts it into your README (joins an existing badge row, never twice). `stet init --badge` does it during setup.
- GitHub Action: [`shamazkhan/stet-action`](https://github.com/shamazkhan/stet-action) runs `stet guard` and `stet check` on every pull request against the merge base and writes the results to the job summary.
- AGENTS.md, PR descriptions, handoff packs and flow docs now link to getstet.dev.

## 0.6.2 — 2026-11-15
- Docs only: clearer npm description and keywords, README rewritten around "guardrails for AI coding agents", generic examples, more FAQ answers and links to the new guides at getstet.dev/guides. No code changes.
- Listed in the official MCP Registry as `io.github.shamazkhan/stet` (`server.json`, `mcpName` in package.json).

## 0.6.1 — 2026-11-15
Fixes from early-tester feedback (thank you!).
- **Carried files.** `stet scope set` now notices uncommitted work from an earlier task and carries it: guard ignores those files while they stay unchanged, and flags them clearly ("carried from earlier work, changed during this task") if the agent touches them again. Previously they were reported as out of scope.
- `--strict` on `stet scope set` refuses to start a scope until the working tree is clean, for teams that want one task per commit.
- `stet scope carry <file,…>` / `stet scope carry --all` marks files as earlier work after the fact. Guard now suggests it when out-of-scope files look like leftovers from before the scope was set.
- New `stet scope done [--commit]`: runs guard and check, commits only the task's files with the `stet pr` message, and closes the scope. Refuses while something is out of scope or failing (`--force` to close anyway).
- `stet pr` leaves carried earlier work out of the change list.
- `stet lock add` refuses a command that is already locked and names the existing lock (`--force` to add anyway). New `stet lock rename L1 "<behaviour>"`.
- `stet init` lists the locks it created (your test suite) so they aren't added twice.

## 0.6.0 — 2026-11-14
- New `stet study "<topic>"`: maps how a part of the codebase works from the code itself — key files, the supporting files they use, entry points (routes in Express, Fastify, FastAPI, Flask, NestJS, Django), a Mermaid flow diagram, covering tests, what protects it (with suggested locks for gaps), recent changes and related decisions. Writes `docs/flows/<topic>.md`.
- Re-running `stet study` refreshes the generated block and keeps your **How it works** and **Notes** sections.
- Drift detection: `stet study` (no topic) and `stet status` flag flows whose code changed since the doc was written.
- `stet context --flow <topic>` packs the flow doc with all its files for your AI; the doc includes a ready "explain this" prompt.
- `stet handoff` lists documented flows; new MCP tool `stet_study`.
- `stet help` links to getstet.dev/docs.

## 0.5.0 — 2026-11-14
- Snapshot locks: `stet lock add "<behaviour>" --snapshot "<command>"` saves the command's output as the approved version in `.stet/snapshots/`. `stet check` fails with a line diff when the output changes (export column order, routes, mapped data…).
- `stet lock approve L3 --why "…"` accepts an intended change and logs it as a decision.
- `--mask "<regex>"` hides volatile output such as timestamps and generated IDs.
- `stet guard` flags snapshot files edited by hand; AGENTS.md and the MCP tools tell agents never to approve snapshots.

## 0.3.0 — 2026-11-14
- Linear integration (optional, needs `LINEAR_API_KEY`): `stet ticket LIN-142` fetches a ticket; `stet scope set LIN-142 --allow …` uses the Linear title as the task.
- The ticket (title, status, priority, labels, link, description) is included at the top of `stet context`, so one paste gives your AI the ticket and the code.
- `stet pr` links the ticket ID to Linear.
- Privacy: only the ticket ID is sent to Linear; tickets are cached in `.stet/.cache/` (gitignored).

## 0.2.0 — 2026-11-14
- New `stet pr`: writes the commit message and PR description from facts — the diff since the scope was set, the ticket ID, scope result, `stet check` results and decisions logged during the task. `--check` runs the locks first, `--base main` compares against a branch.
- Ticket IDs: `stet scope set "LIN-142 Add CSV export" …` (or `--ticket LIN-142`) stores the ticket. It appears in AGENTS.md, context packs, guard output and PR text.
- `stet hook install` now also adds a prepare-commit-msg hook that prefixes commit messages with the ticket ID ("LIN-142: …"), never twice.
- New MCP tool `stet_pr` so Claude Code and Cursor can draft the PR text.
- The pre-commit hook falls back to `npx stet-cli` when stet isn't installed globally.

## 0.1.3 — 2026-11-14
- Stack detection now finds projects in subfolders (e.g. backend/, frontend/, apps/web) and languages from file types, so monorepos with Python + JavaScript are detected correctly.
- stet init creates one test lock per sub-project (e.g. `cd backend && pytest -q`).

## 0.1.2 — 2026-11-13
- Published on npm as stet-cli (the command is still `stet`).

## 0.1.1 — 2026-11-13
- stet check now says when a proof command cannot run (missing script, command not found) instead of reporting a regression.

## 0.1.0 — 2026-11-13
First release: init, sync, scope, guard, lock, check, context, decide, handoff, hook, status, mcp.
