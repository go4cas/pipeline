# Review team pilot: Lock-In

Log for [the Review team pilot](plan.md) on `go4cas/lockin`. One row per PR.

| PR | Findings (high / med / low) | Fixable | Fixed and green | Needs-human | Wrong or noise | I fixed by hand | Cost | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Setup

- **[#115](https://github.com/go4cas/lockin/pull/115), onboarding, 5 Dec.** Installed at `c207571`. Found two setup problems:
  - The Auditor was skipped when the PR opened. With `/audit` in the same workflow, gh-aw treats an opening PR as a command and runs only if the description starts with `/audit`. Fixed by splitting `/audit` into its own wrapper, `review-audit-command.md`.
  - `checks / dependencies` failed with "Forbidden" on both commits, though the dependency graph was on. A re-run a few minutes later passed. Probably the graph hadn't been built for the new branch yet; not confirmed. Noted in `docs/setup.md`.
  - Moving #115 to the fix with `gh aw update` went wrong. It overwrote the Fixer's toolchain block (the `sqlite3`/`shellcheck` step) although it reported the file as left unchanged, stopped because `REVIEW.md` had local edits, and rewrote the Auditor's import to a remote reference cached in `.github/aw/imports/`. Discarded; reinstalled with `gh aw add` at `7a40433` and put Lock-In's two edits back. The installer was a gh-aw build from source, so a release may behave differently.

`gh aw logs` and `gh aw audit <run-id>` give the cost and token counts per run.
