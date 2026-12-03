# Add the pipeline to a product repo

A checklist. Do it once per product. Steps marked **(you)** need the repo owner; the rest can be a PR.

## Before you start

- [ ] **(you)** The product repo is **public**, or on a paid plan. On GitHub Free, rulesets and required checks aren't enforced on private repos.
- [ ] **(you)** `gh aw` is installed locally: `gh extension install github/gh-aw`.

## 1. Secrets (you)

Add these as repository secrets (Settings → Secrets and variables → Actions), or with `gh aw secrets set NAME`. Values live in the password manager, never in a file.

| Secret | For | Notes |
| --- | --- | --- |
| `OPENAI_API_KEY` | Auditor (Codex) | An API key. ChatGPT sign-in isn't supported. gh-aw also accepts `CODEX_API_KEY`. |
| `ANTHROPIC_API_KEY` | Fixer (Claude) | An API key from the Anthropic Console. Claude subscription tokens (`CLAUDE_CODE_OAUTH_TOKEN`) are ignored. |
| `GH_AW_AGENT_TOKEN` | Fixer | Fine-grained PAT, **this repo only**, permission **Contents: read and write**, 90-day expiry. Used only to push an empty commit after a fix so CI runs; pushes made with the default token don't trigger workflows. Replace with a GitHub App later. |

Only add the keys for the engines your wrappers use.

## 2. Labels (you)

- [ ] `needs-human`: the agents add it when a finding needs a decision or a fix failed.

## 3. Files (PR)

Copy these files into the product repo:

| From this repo | To the product | What |
| --- | --- | --- |
| `templates/product/.github/workflows/pipeline-checks.yml` | `.github/workflows/pipeline-checks.yml` | Shared checks caller |
| `teams/review/product/review-audit.md` | `.github/workflows/review-audit.md` | Auditor wrapper |
| `teams/review/product/review-fix.md` | `.github/workflows/review-fix.md` | Fixer wrapper (keep this file name) |
| `teams/review/product/REVIEW.md` | `REVIEW.md` | This product's review rules |

For each further team, copy the files in its `product/` folder the same way: wrappers to `.github/workflows/`, everything else to the repo root.

Then:

- [ ] Replace every `PIPELINE_SHA` with the full commit SHA of the pipeline version you want.
- [ ] In `review-fix.md`, change the **product toolchain** block (`runtimes`, `network`, `steps`) to match the product.
- [ ] Edit `REVIEW.md`: the check commands, what to watch for, what not to touch.
- [ ] Pick engines and models in the wrappers if you want something other than the defaults.
- [ ] Run `gh aw compile`. It writes a `.lock.yml` per wrapper, the `agentic_commands.yml` router for `/audit`, and caches the imports under `.github/aw/`. Commit all of it.

The first compile asks you to approve new secrets (`--approve`). Check that the list is only the keys above.

## 4. Ruleset on `main` (you, after the PR merges)

Settings → Rules → Rulesets → New branch ruleset, target the default branch:

- [ ] Require a pull request before merging.
- [ ] Require status checks: the product's own CI jobs, plus `checks / secrets` and `checks / dependencies` from the pipeline.
- [ ] Block force pushes.

Leave "require approvals" off while you're the only maintainer; the merge itself is your approval.

## 5. Smoke test

- [ ] Open a small PR with a deliberate, fixable bug and a test that would catch it.
- [ ] The Auditor reviews it and dispatches the Fixer.
- [ ] The Fixer pushes a `fix(review):` commit and CI runs on it.
- [ ] Comment `/audit`: the Auditor runs again and finds nothing.

## Updating the pipeline version

Bump `PIPELINE_SHA` in the wrappers and the checks caller, run `gh aw compile`, and open a PR. Changing only the prompt text of a team needs no recompile in this repo, but the product still has to bump the SHA to get it.
