# Pilot: Review team

**Goal:** the Review team does steps 10 to 13 (merge check, audit, reports, fixes) on real PRs, without me carrying anything by hand except the merge.

**Repos:** Lock-In first. A second product, to be chosen, proves the team works unchanged in a repo with a different stack.

**Engines:** Auditor on Codex, Fixer on Claude, both with API keys. A different model checks the one that wrote the code.

## Done when

1. Ten real PRs on Lock-In go through the team.
2. On at least seven, I merge without fixing anything the Auditor or Fixer should have caught.
3. The second product runs the same team files at the same pipeline SHA. Only its wrappers and `REVIEW.md` differ.
4. Cost per PR is known and acceptable.

## What the pilot has to confirm

These come from the gh-aw docs and source but haven't been seen working yet:

- [ ] The Fixer's push plus the `GH_AW_AGENT_TOKEN` empty commit makes the product's required checks run.
- [ ] The Auditor's dispatch passes the PR context, so the Fixer checks out the PR branch (gh-aw's automatic PR checkout) rather than `main`.
- [ ] The Fixer passes gh-aw's role check when the Auditor dispatches it (the sender is `github-actions[bot]`).
- [ ] `/audit` works through the generated `agentic_commands.yml` router.
- [x] The team installs with `gh aw add` at a pinned commit, nested `rules/baseline.md` included, and `gh aw update` finds it. Dry run on a Lock-In clone, 5 Dec.
- [ ] Codex (`gpt-5.5`) and Claude (`sonnet`) aliases resolve on plain API keys.
- [ ] Bun is available to the agent inside the sandbox, and `bun install` works through the firewall with `network: [defaults, node]`.

## Logs

One file per repo in this folder, with a row per PR: [lockin.md](lockin.md). The second repo gets its own file when it's chosen.

## Stop or change course if

- More than a third of findings are wrong or noise after `REVIEW.md` has been tuned twice.
- The Fixer pushes something that breaks `main` after merge.
- The setup needs more than `gh aw add`, the checks caller and the checklist in `docs/setup.md`.

## Out of scope for v0.1

Other teams (idea, specs, design, architecture, implementation, docs, release), a dashboard, GitHub Projects automation, and the GitHub App. Each waits until this pilot is done.
