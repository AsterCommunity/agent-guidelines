# Working modes

Process modes used by AsterCommunity agent teams. Each file describes one mode. They share the same git, review and approval rules.

| Mode | Use it when | File |
| --- | --- | --- |
| Lead mode | Work is large enough to split across several agents | [lead-mode.md](lead-mode.md) |
| Fast-fix mode | A related set of issues can land in one review cycle | [fast-fix-mode.md](fast-fix-mode.md) |
| Safe fast-fix mode | A fast-fix PR must pass CI and full local validation on the final head before merge | [safe-fast-fix-mode.md](safe-fast-fix-mode.md) |
| AFK mode | The maintainer is away and work continues on branches | [afk-mode.md](afk-mode.md) |
| Stacked PRs | One change depends on another change that is not merged yet | [stacked-prs.md](stacked-prs.md) |

Modes combine. A lead in fast-fix or safe fast-fix mode can open stacked PRs while the maintainer is AFK. Safe fast-fix is fast-fix plus a hard CI gate; use plain fast-fix when CI may lag.

These files describe process. Project standards and briefs add technical requirements. If a brief conflicts with this folder, the coordinator stops and asks the maintainer.

## Rules that apply in every mode

- Every commit is GPG-signed (`%G?` = `G`), including merge commits, squashes and `commit-tree -S`.
- Commits and PR text are in English, use conventional-commit titles, and carry no AI attribution.
- One owner per branch. Never run two agents on the same branch.
- Do not delete remote branches after a merge.
- Do not merge on a standing plan. A merge needs the maintainer's approval for that PR and that head. The `Review: Human Approved` label counts as approval.
- Review threshold in one round: more than 3 Major findings for the whole PR, or more than 5 Minor findings per closed issue, stops the PR for a decision. Count distinct root causes. Documentation-only findings do not count.
- Never discard uncommitted work. Do not run `git gc`, `repack`, `prune`, bare `stash`, `reset --hard` or `checkout --`.
- Clean only the worktrees, build targets and containers you created. Leave other agents' resources and the maintainer's test environments alone.
