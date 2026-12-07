# pipeline

Teams of AI agents that run my build process inside GitHub. Built on [GitHub Agentic Workflows](https://github.github.com/gh-aw/) (gh-aw).

This repo is the **blueprint**: the team definitions, shared checks and templates. Each product repo keeps thin wrappers that pick the trigger, the engine and the model, and import a team from here at a pinned commit.

**Status: stopped.** v0.1 had one team, Review, piloted on Lock-In and removed on 7 Dec 2026: pay-per-use cost and setup weight outweighed the benefit. See [the pilot's outcome](pilots/review/plan.md#outcome-stopped-7-dec). Kept as a record; nothing here is in use.

## How it works

1. **Every stage's output is a pull request.** Merge is the gate, and a human merges.
2. **A human starts each stage**: a PR opening, a `/command` or a label. Agents hand off to each other only inside a stage.
3. **Deterministic work stays in plain Actions.** Secret scans, dependency review, tests and builds are ordinary CI jobs. Agents don't do what a script can.
4. **GitHub is the UI.** Pull requests, reviews, labels and the mobile app. No custom UI.
5. **Swap the model, keep the team.** An agent file has no engine. The product's wrapper sets `engine:` and `model:`, so Claude, Codex, Copilot or any other gh-aw engine can run it.

## Teams

| Team | Covers | Agents | Status |
| --- | --- | --- | --- |
| [Review](teams/review/) | Steps 10 to 13: merge, audit, reports, fixes | Auditor, Fixer | Pilot stopped |

## Layout

```
teams/<team>/
  README.md              team card: agents, flow, contract with a product
  aw.yml                 package manifest: what `gh aw add` installs in a product
  <agent>.md             one file per agent, at the team root
  rules/                 prompt fragments the team's agents import
  product/               the files a product gets: wrappers and config
shared/                  cross-team fragments (none yet)
templates/product/       product-wide files, whatever the teams
.github/workflows/       reusable deterministic checks
pilots/<team>/           plan.md, plus one log per repo
docs/                    setup and other guides
```

| Kind | Goes in | Rule |
| --- | --- | --- |
| Agent | `teams/<team>/<agent>.md` | **Always at the team root.** A product imports agents from GitHub, and a remote import can only reach files in its own folder or below. An agent in a subfolder couldn't import `rules/`. |
| Team rules | `teams/<team>/rules/` | Imported by that team's agents only, always as `./rules/<file>.md`. Without the `./`, a local compile looks in the product's `.github/workflows/` instead. |
| Cross-team rules | `shared/` | Imported by the product wrapper, next to the agent, because an agent can't reach up to `shared/`. |
| Product wrappers and config | `teams/<team>/product/` | Installed by `gh aw add` through the team's `aw.yml`: wrappers to `.github/workflows/`, config to `.github/aw/`. |
| Product-wide files | `templates/product/` | Same path in the product as here. |
| Deterministic checks | `.github/workflows/` | GitHub only runs reusable workflows from there. No agents. |
| Pilot | `pilots/<team>/` | `plan.md` with the goal and done criteria, and `<repo>.md` logs. |
| Anything new (evals, scripts, schemas) | `teams/<team>/<kind>/` | Same pattern. |

Make a folder only when its first file exists.

## Using a team in a product

See [docs/setup.md](docs/setup.md). In short: add the secrets, run `gh aw add go4cas/pipeline/teams/<team>@<commit>` in the product, edit `.github/aw/REVIEW.md` and the toolchain block, and open a PR.

Products install a full commit SHA, never a branch, so a change here reaches a product only when that product runs `gh aw update` in a PR of its own.

## Rules for this repo

1. **Public.** Nothing private about a product, nothing about weak spots, no secret values. Secret *names* are fine.
2. **Small.** Add a team only when the previous one runs in a real product without me fixing it by hand.
3. **Every third-party action is pinned to a full commit SHA**, with the version in a comment.
