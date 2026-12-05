# Review rules

Installed at `.github/aw/REVIEW.md`. The pipeline's review team reads this file before every review and fix. It adds to the pipeline's review baseline and wins where they disagree. Keep it short.

## Checks

Commands that prove a change works. The Fixer runs all of them and pushes only if all pass.

```sh
bun install --frozen-lockfile
bun run typecheck
bun test
```

## Watch for

What matters most in this product. Examples; replace them.

- Anything that sends user data off the device.
- Changes to auth, sessions or token handling.

## Don't touch

Paths the agents must never change.

- `.github/`, which includes this file
- `bun.lock`

## Out of scope

Things not to report.

- Style and formatting: the linters own them.
