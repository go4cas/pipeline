---
name: "Review: Fixer"
description: Runs the pipeline's Fixer on a pull request. The Auditor dispatches it; you can also run it by hand.
# This wrapper picks the trigger, engine, model and the product's toolchain.
# Replace PIPELINE_SHA with a full commit SHA from go4cas/pipeline, then run `gh aw compile`.
# The file name must stay `review-fix.md`: the Auditor dispatches it by that name.
on:
  workflow_dispatch:
    inputs:
      pull_request_number:
        description: Pull request number to fix
        type: number
        required: true
permissions:
  contents: read
  pull-requests: read
  issues: read
engine:
  id: claude
  model: sonnet
imports:
  - go4cas/pipeline/teams/review/fixer.md@PIPELINE_SHA
# --- Product toolchain: change this block per product. Example: Bun. ---
runtimes:
  bun:
    version: "1.4.5"
network:
  allowed: [defaults, node]
# Host steps run on the default branch, before gh-aw checks out the PR. Install the PR's
# own dependencies from inside the agent (REVIEW.md lists `bun install` first).
steps:
  - name: Install dependencies
    run: bun install --frozen-lockfile
# --- End product toolchain ---
timeout-minutes: 30
---

<!-- Product notes for the Fixer go here. The check commands live in REVIEW.md. -->
