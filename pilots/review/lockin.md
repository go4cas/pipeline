# Review team pilot: Lock-In

Log for [the Review team pilot](plan.md) on `go4cas/lockin`. One row per PR.

| PR | Findings (high / med / low) | Fixable | Fixed and green | Needs-human | Wrong or noise | I fixed by hand | Cost | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [#116](https://github.com/go4cas/lockin/pull/116) smoke test A | 0 / 1 / 0 | 1 | Yes: `fix(review):` commit, 1,249 tests passed in the sandbox, all four required checks green | 0 | 0 | 0 | Final run: Auditor ~$0.3 (OpenAI), Fixer ~$0.18 (Anthropic) | Planted off-by-one in `daysUntilQuiz`. Took four `/audit` runs to get the setup right (see Setup). Closed, not merged. |

## Setup

- **[#115](https://github.com/go4cas/lockin/pull/115), onboarding, 5 Dec.** Installed at `c207571`. Found two setup problems:
  - The Auditor was skipped when the PR opened. With `/audit` in the same workflow, gh-aw treats an opening PR as a command and runs only if the description starts with `/audit`. Fixed by splitting `/audit` into its own wrapper, `review-audit-command.md`.
  - `checks / dependencies` failed with "Forbidden" on both commits, though the dependency graph was on. A re-run a few minutes later passed. Probably the graph hadn't been built for the new branch yet; not confirmed. Noted in `docs/setup.md`.
  - The Auditor's first run on smoke test A (#116) failed in setup: "Can't find 'action.yml' under .../actions/setup". The lock files had been compiled with my gh-aw built from source, which compiles in dev mode. Recompiled with a v1.4.8 release build, setup steps pinned to the `github/gh-aw-actions` v1.4.8 commit, in [#118](https://github.com/go4cas/lockin/pull/118). The team's files needed no change for v1.4.8.
  - Smoke test A (#116), after `/audit`: the Auditor found the planted off-by-one, marked it `fixable` and started the Fixer. The Fixer failed at "Checkout PR branch": `Refusing PR checkout: unable to identify centralized workflow_dispatch`. gh-aw only lets a run started by `github-actions[bot]` check out a PR if its own `/command` or label router started it. Fix: the Auditor starts the Fixer with `GH_AW_AGENT_TOKEN`, which now also needs Actions: read and write.
  - Smoke test A, second `/audit` after #120: the Fixer started as the token's owner and checked out the PR. It found the fix but couldn't run the checks (`bun: command not found`: setup-bun installs to `~/.bun`, which the sandbox doesn't mount), so it didn't push, labelled `needs-human` and commented. Correct behaviour; fixed by copying Bun to `/usr/local/bin`.
  - In that run the Auditor (Codex) didn't find `review_fix` among its tools, called `report_incomplete` four times, then used the `safeoutputs` CLI. The hand-off worked but the run showed as failed. The Auditor's instructions now name the tool and the CLI fallback.
  - The Auditor on [#122](https://github.com/go4cas/lockin/pull/122) stopped with "Quota exceeded" from OpenAI after about five Auditor runs that day. Billing, not the pipeline; every Codex run fails until the account is topped up.
  - Smoke test A passed on the fourth `/audit`, after #122. The Auditor again made a stray `report_incomplete` call after a correct hand-off, so its run showed as failed; instructions tightened again.
  - Cost: gh-aw's estimates put the day's OpenAI use at about $2.50, but a $5 spend limit on the key was reached. Auditor runs read 380K–880K input tokens, mostly cached; setup PRs cost most because the Auditor read whole lock files. Generated files are now skipped.
  - On [#126](https://github.com/go4cas/lockin/pull/126) the Auditor rightly flagged that its own step 2 contradicted the new generated-files rule (cost ~38 AIC, down from 45–55 on earlier setup PRs), but marked it `fixable` although the fix is under `.github/`. The Fixer correctly refused, then called `report_incomplete`, so gh-aw opened tracking issue #127. Fixed: such findings are `needs-human`, and the Fixer ends with `needs-human` instead. gh-aw had opened seven tracking issues by then (#117–#127), one per failed run.
  - Moving #115 to the fix with `gh aw update` went wrong. It overwrote the Fixer's toolchain block (the `sqlite3`/`shellcheck` step) although it reported the file as left unchanged, stopped because `REVIEW.md` had local edits, and rewrote the Auditor's import to a remote reference cached in `.github/aw/imports/`. Discarded; reinstalled with `gh aw add` at `7a40433` and put Lock-In's two edits back. The installer was a gh-aw build from source, so a release may behave differently.

`gh aw logs` and `gh aw audit <run-id>` give the cost and token counts per run.
