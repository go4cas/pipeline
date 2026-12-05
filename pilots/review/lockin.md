# Review team pilot: Lock-In

Log for [the Review team pilot](plan.md) on `go4cas/lockin`. One row per PR.

| PR | Findings (high / med / low) | Fixable | Fixed and green | Needs-human | Wrong or noise | I fixed by hand | Cost | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Setup

- **[#115](https://github.com/go4cas/lockin/pull/115), onboarding, 5 Dec.** Installed at `c207571`. Found two setup problems:
  - The Auditor was skipped when the PR opened. With `/audit` in the same workflow, gh-aw treats an opening PR as a command and runs only if the description starts with `/audit`. Fixed by splitting `/audit` into its own wrapper, `review-audit-command.md`.
  - `checks / dependencies` failed with "Forbidden": the dependency graph was off. Added to `docs/setup.md`.

`gh aw logs` and `gh aw audit <run-id>` give the cost and token counts per run.
