# Fast-fix mode

Fast-fix mode is the default for AsterCommunity repositories. One PR may close several related issues when they share a theme or a crate. There is no fixed line cap for the PR.

When a red default branch would block other work or the maintainer asks for it, use [safe fast-fix mode](safe-fast-fix-mode.md): the same bundling, plus a hard gate that CI is green and every fmt, clippy and test check was run on the final head before merge.

## When to bundle

Bundle issues when they touch the same area, share a review path, or would otherwise repeat the same setup and checks. Split a PR only when the parts conflict with each other, need different reviewers, or the maintainer asks for a split.

## PR body

The body starts with a summary and a list such as `Closes #100, closes #101, closes #67, closes #128`. Then give one section per issue:

- the change and why it is shaped that way;
- the acceptance items from the issue and how each was tested;
- mutation checks: what was changed in the code, which test failed;
- any behaviour change or breaking API change;
- implementation and test line counts.

Put anything the maintainer has to decide in its own section. Do not hide it in a long summary.

## What still applies

Fast-fix mode changes how many issues fit in one PR. It does not lower any acceptance rule:

- Every issue's acceptance items are met.
- Tests are complete, including boundary cases and failure paths. Tests do not count toward a line target.
- On-disk format compatibility follows the project's rule. At present ACME reads the v0.1.0-alpha.4 files read-only (account and issuance journals v1) and marks every legacy conversion path `// TODO(v0.1.0-beta.1)`; older formats have no compatibility path. Breaking API changes are listed in the changelog.
- A review round stops for a decision when it finds more than 3 Major findings for the whole PR, or more than 5 Minor findings per closed issue. Count distinct root causes; documentation-only findings do not count. A PR closing three issues may have up to 15 Minor findings; eight distinct Minor root causes still stop it.
- Review fixes that add a new mechanism go into a follow-up PR stacked on the original, not into an endless patch round.
- The maintainer approves every merge. Only the maintainer merges in AsterDrive and AsterYggdrasil unless they explicitly name a PR for the coordinator to merge.
- Validation covers every issue in the PR. List the commands, the commit they ran on and anything not run.

## Example

A single PR closes #126, #127 and #129: certificate maintenance isolation, a flaky CLI test and interrupted `cert remove --all`. Its body has three issue sections, one summary, a list of validation commands and a mutation table. If review finds two Minor root causes, the author fixes them in the same PR. If it finds eight, the lead reports to the coordinator before fixing anything.
