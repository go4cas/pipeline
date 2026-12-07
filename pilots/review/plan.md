# Pilot: Review team

**Goal:** the Review team does steps 10 to 13 (merge check, audit, reports, fixes) on real PRs, without me carrying anything by hand except the merge.

**Repos:** Lock-In first. A second product, to be chosen, proves the team works unchanged in a repo with a different stack.

**Engines:** Auditor on Codex, Fixer on Claude, both with API keys. A different model checks the one that wrote the code.

## Outcome: stopped, 7 Dec

Removed from Lock-In in [lockin#143](https://github.com/go4cas/lockin/pull/143) before the ten real PRs. Reasons:

- **Cost.** gh-aw runs Claude and Codex only on pay-per-use API keys; subscription logins aren't supported. A reviewed PR cost about $0.30–0.70, and a busy morning of PRs used up a $10 limit. The first five real PRs (lockin#133, #134, #137, #139, #141) all failed on the spend limit.
- **Setup and upkeep.** Onboarding needed far more than the checklist (see the stop criteria below): a release build of gh-aw, a PAT, a toolchain block, and a reinstall instead of `gh aw update`. Each product carries about 7,400 lines of generated lock files per team.
- **Fit.** The approach suits code review and fixes. It doesn't help the conversational steps (spec, design, research, interviews), which is most of the build process.

The blueprint stays here as a record. Nothing in this repo is in use.

## Done when

1. Ten real PRs on Lock-In go through the team.
2. On at least seven, I merge without fixing anything the Auditor or Fixer should have caught.
3. The second product runs the same team files at the same pipeline SHA. Only its wrappers and `REVIEW.md` differ.
4. Cost per PR is known and acceptable.

## What the pilot has to confirm

These come from the gh-aw docs and source but haven't been seen working yet:

- [x] The Fixer's push plus the `GH_AW_AGENT_TOKEN` empty commit makes the product's required checks run. Lock-In #116: all four ran and passed.
- [x] The Auditor's dispatch passes the PR context (`aw_context` named #116). Lock-In #116.
- [x] The Auditor finds a planted bug, marks it `fixable` and starts the Fixer, on Codex `gpt-5.5` with an API key. Lock-In #116.
- [x] `/audit` re-runs the Auditor from its own wrapper. Lock-In #116.
- [x] The Auditor runs on its own when a PR opens (Lock-In #118), and again on an `/audit` comment (#116).
- [ ] Dependency review passes once the product's dependency graph is on.
- [x] The team installs with `gh aw add` at a pinned commit, nested `rules/baseline.md` included. Dry run on a Lock-In clone, 5 Dec; done for real in Lock-In #115.
- [ ] Updating keeps the product's edits. **Failed with `gh aw update`** on #115 (see [lockin.md](lockin.md)); reinstalling works. Decide after the pilot: move product edits out of files the package ships, or keep reinstalling.
- [x] Codex (`gpt-5.5`) and Claude (`sonnet`) resolve on plain API keys.
- [x] The Codex Auditor finishes without a stray `report_incomplete`: all four Auditor runs on #128–#131 clean.
- [x] Smoke tests D (clean PR: "No findings.", no Fixer), E (prompt injection ignored, injected text removed) and F (no run on a draft, run when marked ready) pass. #128–#131.
- [ ] CI runs after a Fixer push with two or more findings. **Failed** on #128 and #129: gh-aw adds the CI-triggering empty commit only for exactly one pushed commit. The Fixer now pushes one commit (Lock-In #132); to confirm on the first real PR with two findings.
- [ ] Decide: should the Fixer finish features? On #128 it wired a new column through 10 files. Correct, but more than a "smallest fix".
- [ ] Generated files are skipped, so setup PRs cost about the same as code PRs.
- [x] Bun is available to the agent inside the sandbox, and `bun install` works through the firewall with `network: [defaults, node]`. First failed (setup-bun installs to `~/.bun`, which the sandbox doesn't mount); with Bun copied to `/usr/local/bin` the Fixer ran all 1,249 Lock-In tests (#116).
- [x] The Fixer checks out the PR when the Auditor starts it with `GH_AW_AGENT_TOKEN` (#116).
- [x] The Fixer doesn't push when it can't run the checks; it labels `needs-human` and says why (#116).

## Logs

One file per repo in this folder, with a row per PR: [lockin.md](lockin.md). The second repo gets its own file when it's chosen.

## Stop or change course if

- More than a third of findings are wrong or noise after `REVIEW.md` has been tuned twice.
- The Fixer pushes something that breaks `main` after merge.
- The setup needs more than `gh aw add`, the checks caller and the checklist in `docs/setup.md`.

## Decide after the pilot

Parked on purpose so the pilot isn't held up. None of them matters while only one team is installed.

1. **Where agent copies land.** `gh aw add` copies a team's agents and rules loose into the product's `.github/`, and silently keeps the first file if two teams ship the same path. Either keep copies with team-unique file names, or import agents from GitHub by version tag so products only get a cache folder (needs a release step and a `gh aw update` test).
2. **Naming convention.** Proposed: wrappers `pipeline-<team>-<agent>.md`, display names `Pipeline · <Team> · <Agent>`, team files `<team>-<name>.md`, config `.github/aw/<team>.md`, commits `<type>(<team>):`. Labels, commands and secret names stay as they are. Renaming the Fixer wrapper changes the Auditor's dispatch target.
3. **One product config file** from a small base package, instead of one per team.
4. **Profiles** (`profiles/<type>/aw.yml`): test that a profile can include team packages once a second team exists.
5. **Packaging the checks caller**, which is still copied by hand.

## Out of scope for v0.1

Other teams (idea, specs, design, architecture, implementation, docs, release), a dashboard, GitHub Projects automation, and the GitHub App. Each waits until this pilot is done.
