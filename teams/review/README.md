# Review team

Reviews a pull request, fixes what it safely can, and leaves the merge to a human. Covers steps 10 to 13 of my process (merge, audit, reports, fixes).

## Agents

| Agent | Does | Can write | Template engine |
| --- | --- | --- | --- |
| [Auditor](auditor.md) | Reviews the PR and posts findings, each marked `fixable` or `needs-human`. Never approves. | Review comments, one `COMMENT` review, the `needs-human` label, one dispatch of the Fixer | Codex |
| [Fixer](fixer.md) | Fixes the `fixable` findings on the PR branch and runs the product's checks. Pushes only if they pass. | Commits to the PR branch, replies to review comments, one comment, the `needs-human` label | Claude |

Both follow [rules/baseline.md](rules/baseline.md), plus the product's `REVIEW.md`.

## Flow

```
PR opened or /audit
      │
      ▼
  Auditor  (read-only)
      │  review comments, one COMMENT review, never approves
      ├── fixable findings ──► dispatches Fixer
      └── needs-human findings ──► label `needs-human`

  Fixer
      │  fixes, runs REVIEW.md checks, pushes only if they pass
      │  if a check fails: no push, label `needs-human`, one comment
      ▼
  CI re-runs on the push ──► human reviews and merges
```

The Fixer never calls the Auditor back. To review again, comment `/audit`.

## Contract with a product

| The product provides | Used by |
| --- | --- |
| `.github/workflows/review-audit.md` wrapper, with the trigger, engine and model | Auditor |
| `.github/workflows/review-fix.md` wrapper, with that exact file name and a `workflow_dispatch` input `pull_request_number` (number, required) | Fixer, and the Auditor's dispatch |
| `REVIEW.md` at the repo root, listing the check commands | Both |
| Label `needs-human` | Both |
| Secret for each engine's API key (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) | The wrappers |
| Secret `GH_AW_AGENT_TOKEN`: fine-grained PAT, this repo only, Contents read and write | Fixer, to push an empty commit so CI runs after a fix |

Templates for all of these are in [product/](product/). Setup steps are in [docs/setup.md](../../docs/setup.md).

## Pilot

[pilots/review/](../../pilots/review/)
