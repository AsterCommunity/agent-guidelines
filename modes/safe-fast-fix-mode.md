# Safe fast-fix mode

Safe fast-fix mode bundles related issues into one PR exactly as [fast-fix mode](fast-fix-mode.md) does, but with a hard validation gate: the CI of the final head must be green before merge, and every check the project's standard requires must have been run on that head.

## When to use

Fast-fix mode stays the default. Use safe fast-fix when the maintainer asks for it, or when a failing default branch would block other work. Splitting and review rules are the same as fast-fix mode: bundle issues by theme or crate, split only when the parts conflict, need different reviewers, or the maintainer asks.

## Rules

- **CI must be green.** Do not merge on a failing or pending CI run, and do not merge first and fix CI afterwards. A failure is fixed on the PR before asking for approval; an infrastructure failure may be rerun once it is separated from a code failure.
- **Run the full validation locally on the exact head** before calling it ready — the same checks CI runs:
  - the formatter check (`cargo fmt --all -- --check`, or the project's formatter for non-Rust files);
  - clippy with `-D warnings` on every toolchain and feature combination CI uses;
  - every touched test set on every backend the change reaches, and the project's guards and generated-file checks;
  - the docs build when docs change;
  - `--locked` wherever CI uses it.
- **Nothing is deferred to CI.** "CI will catch it" is not a reason to skip a check; if a check was not run, say so before calling the head ready.
- **Report the exact results**: each command, the commit it ran on, and its exit code. Never write "all tests pass" without naming what ran.
- **Every issue's acceptance items are met**, tests cover boundary and failure paths, and the review threshold counts root causes — the same as fast-fix mode.
- **Stacked PRs**: wait for the required CI on the retargeted head before asking for approval, as in [stacked-prs.md](stacked-prs.md).

## Difference from fast-fix mode

Fast-fix mode allows CI to lag: a related fix may land in a follow-up PR after merge. Safe fast-fix mode does not — the PR is complete only when the final head passes CI and local validation.
