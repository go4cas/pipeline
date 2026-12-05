# Add the pipeline to a product repo

A checklist. Do it once per product. Steps marked **(you)** need the repo owner; the rest can be a PR.

## Before you start

- [ ] **(you)** The product repo is **public**, or on a paid plan. On GitHub Free, rulesets and required checks aren't enforced on private repos.
- [ ] **(you)** `gh aw` is installed locally from a **release**: `gh extension install github/gh-aw`. Check with `gh aw version`. A build from source compiles workflows that point at `./actions/setup` in the product, and they fail on their first run.
- [ ] **(you)** The dependency graph is on: Settings → Advanced Security (or Code security) → Dependency graph → Enable. It's needed for `checks / dependencies`. If that check fails with "Forbidden" on the first PR although the graph is on, re-run it: on Lock-In the re-run passed a few minutes later.

## 1. Secrets (you)

Add these as repository secrets (Settings → Secrets and variables → Actions), or with `gh aw secrets set NAME`. Values live in the password manager, never in a file. OpenAI, Anthropic and GitHub show a new key only once: save it to the password manager first, then paste it into GitHub's form. If it's lost, delete the key and make a new one.

| Secret | For | Notes |
| --- | --- | --- |
| `OPENAI_API_KEY` | Auditor (Codex) | An API key. ChatGPT sign-in isn't supported. gh-aw also accepts `CODEX_API_KEY`. |
| `ANTHROPIC_API_KEY` | Fixer (Claude) | An API key from the Anthropic Console. Claude subscription tokens (`CLAUDE_CODE_OAUTH_TOKEN`) are ignored. |
| `GH_AW_AGENT_TOKEN` | Auditor, Fixer | Fine-grained PAT, **this repo only**, permissions **Contents: read and write** and **Actions: read and write**, 90-day expiry. The Auditor uses it to start the Fixer: gh-aw won't check out a PR in a run started with the default token. The Fixer uses it to push an empty commit after a fix so CI runs; pushes made with the default token don't trigger workflows. Runs it starts show as started by the token's owner. Replace with a GitHub App later. |

Only add the keys for the engines your wrappers use.

## 2. Install the team (PR)

From a clone of the product repo, on a new branch:

```sh
gh aw add go4cas/pipeline/teams/review@<commit>
```

Use a full commit SHA from this repo. The command installs the team from its `aw.yml`:

| Added to the product | What |
| --- | --- |
| `.github/workflows/review-audit.md`, `review-audit-command.md`, `review-fix.md` | The wrappers, with `source:` recording the pipeline commit. The Auditor has two: one runs when a PR opens, the other on an `/audit` comment |
| `.github/workflows/*.lock.yml` | The compiled workflows GitHub actually runs |
| `.github/auditor.md`, `.github/fixer.md`, `.github/rules/` | Copies of the agents and their rules at that commit |
| `.github/aw/REVIEW.md` | This product's review rules, to edit |
| `.github/aw/packages/*.json` | What was installed, from which commit, with checksums, so `gh aw update` and removal work |
| `.gitattributes` | Marks lock files as generated |

The first install in a repo also adds `.github/skills/agentic-workflows/` and `.vscode/settings.json` for Copilot and VS Code. Leave them out of the commit unless you want them.

Then:

- [ ] Copy `templates/product/.github/workflows/pipeline-checks.yml` to `.github/workflows/` and replace `PIPELINE_SHA` with the same commit. It isn't packaged yet.
- [ ] In `review-fix.md`, change the **product toolchain** block (`runtimes`, `network`, `steps`) to match the product. The agent's sandbox sees system paths (`/usr`, `/opt`) but not tools installed under the runner's home, such as `~/.bun`: copy those into `/usr/local/bin`, as the Bun example does. `apt-get` installs are fine.
- [ ] Edit `.github/aw/REVIEW.md`: the check commands, what to watch for, what not to touch.
- [ ] Change engines and models in the wrappers if you want something other than the defaults. Keep both Auditor wrappers on the same engine and model.
- [ ] Run `gh aw compile --approve` and check the model keys it lists are only the ones above. The other names in the lock files (`GH_AW_*`, `COPILOT_GITHUB_TOKEN`) are optional gh-aw settings and can stay unset.
- [ ] Commit and open a PR.

The `needs-human` label is created the first time an agent uses it.

## 3. Ruleset on `main` (you, after the PR merges)

If the product already has a ruleset on `main` (Lock-In did), edit it: Settings → Rules → Rulesets → open it → **Require status checks to pass** → **+ Add checks** → add `checks / secrets` and `checks / dependencies`, choosing the **GitHub Actions** source → **Save changes**. The names are only offered once those checks have run, so do this after the PR merges. Leave its other rules as they are.

Otherwise, Settings → Rules → Rulesets → New branch ruleset, target the default branch:

- [ ] Require a pull request before merging.
- [ ] Require status checks: the product's own CI jobs, plus `checks / secrets` and `checks / dependencies` from the pipeline.
- [ ] Block force pushes.

Leave "require approvals" off while you're the only maintainer; the merge itself is your approval.

## 4. Smoke test

- [ ] Open a small PR with a deliberate, fixable bug and a test that would catch it.
- [ ] The Auditor reviews it and dispatches the Fixer.
- [ ] The Fixer pushes a `fix(review):` commit and CI runs on it.
- [ ] Comment `/audit`: the Auditor runs again and finds nothing.

## Updating the pipeline version

**Don't use `gh aw update` for now.** On Lock-In it overwrote the Fixer's toolchain block, refused to continue because `REVIEW.md` had been edited, and moved one import to a different layout (`.github/aw/imports/`). See [pilots/review/lockin.md](../pilots/review/lockin.md).

Until that's solved, reinstall on a branch:

1. Save `.github/aw/REVIEW.md` and the toolchain block in `review-fix.md`, plus any engine or model changes.
2. Delete the team's files (the table in step 2) and run `gh aw add go4cas/pipeline/teams/<team>@<new commit>`.
3. Put your edits back, bump the checks caller's SHA, run `gh aw compile --approve` and open a PR. The diff should show only the pipeline's changes.
