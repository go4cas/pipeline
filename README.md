# pipeline

Teams of AI agents that run my build process inside GitHub. Built on [GitHub Agentic Workflows](https://github.github.com/gh-aw/) (gh-aw).

This repo is the **blueprint**: the team definitions, shared checks and templates. Each product repo keeps thin wrappers that pick the trigger, the engine and the model, and import a team from here at a pinned commit.

**Status: v0.1.** One team, Review, being piloted on one product. Nothing else yet, on purpose.

## How it works

1. **Every stage's output is a pull request.** Merge is the gate, and a human merges.
2. **A human starts each stage**: a PR opening, a `/command` or a label. Agents hand off to each other only inside a stage.
3. **Deterministic work stays in plain Actions.** Secret scans, dependency review, tests and builds are ordinary CI jobs. Agents don't do what a script can.
4. **GitHub is the UI.** Pull requests, reviews, labels and the mobile app. No custom UI.
5. **Swap the model, keep the team.** A team file has no engine. The wrapper sets `engine:` and `model:`, so Claude, Codex, Copilot or any other gh-aw engine can run it.

## What's here

| Path | What |
| --- | --- |
| `teams/review/` | The **Review team**: `auditor.md` reviews a PR and posts findings; `fixer.md` fixes the `fixable` ones on the PR branch; `baseline.md` holds the review rules both follow. Shared gh-aw components: no trigger, no engine. |
| `.github/workflows/checks.yml` | **Shared checks**, a reusable workflow: secret scan (gitleaks) and dependency review. Products call it and make its jobs required. |
| `templates/product/` | What a product repo adds: the two wrappers, the checks caller and a `REVIEW.md`. |
| `docs/setup.md` | Checklist to add the pipeline to a product repo. |
| `pilots/review-team.md` | The pilot plan for the Review team and what it has to prove. |

## The Review team

Covers steps 10 to 13 of my process (merge, audit, reports, fixes), which I've been doing by hand.

```
PR opened or /audit
      │
      ▼
  Auditor  (read-only; Codex in the template)
      │  review comments, one COMMENT review, never approves
      ├── fixable findings ──► dispatches Fixer
      └── needs-human findings ──► label `needs-human`
                                   │
  Fixer  (Claude in the template)  ◄┘
      │  fixes, runs REVIEW.md checks, pushes only if they pass
      ▼
  CI re-runs on the push ──► human reviews and merges
```

The Fixer never calls the Auditor back. To review again, comment `/audit`.

## Using a team in a product

See [docs/setup.md](docs/setup.md). In short, copy `templates/product/` into the product repo, replace `PIPELINE_SHA` with a commit SHA from this repo, edit `REVIEW.md`, add the secrets and run `gh aw compile`.

Wrappers pin a full commit SHA, never a branch, so a change here reaches a product only when that product bumps the SHA in a PR of its own.

## Rules for this repo

1. **Public.** Nothing product-specific, nothing about weak spots, no secret values. Secret *names* are fine.
2. **Small.** Add a team only when the previous one runs in a real product without me fixing it by hand.
3. **Every third-party action is pinned to a full commit SHA**, with the version in a comment.
