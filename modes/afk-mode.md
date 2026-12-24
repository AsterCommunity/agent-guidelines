# AFK mode

The maintainer says they are away, or a long pause is expected. Work continues on branches, but the default branch stays still.

## Hard rules

- Do not merge PRs, publish releases or push to the default branch.
- Do not treat a plan, a ready queue or a "merge when done" wish as approval. An explicit approval for a specific PR head remains valid only for that head. If there is any doubt whether the approval covers the current head, leave the PR in the queue.
- Agents may push their own branches, open PRs, update PR bodies and open stacked PRs.
- Do not make outward-facing announcements, publish advisories or perform irreversible operations.
- Do not delete remote branches. Do not touch the maintainer's test environments, volumes or containers.
- Every commit follows the normal signing and attribution rules.

## What the coordinator does

1. Keep leads and sub-agents working on approved scope.
2. Watch CI for each PR. Separate code failures from infrastructure failures such as a runner that never started or a network outage. Rerun infrastructure failures; send code failures to the owning lead.
3. Check each PR when it arrives: head, base, title, body, issue list, signed commits, review result, validation evidence and CI.
4. Keep a ready-to-merge queue. One entry per PR, with repository, PR number, short head, issues, risk, review state, CI state and the decision needed.
5. Keep stacked PRs moving. Track which PR is the base of each stack, and do not report a stacked PR as CI green before it is retargeted to the default branch. See [stacked-prs.md](stacked-prs.md).
6. Record questions that need product semantics, a security decision or an irreversible choice instead of guessing. Put them next to the queue entry.
7. Clean finished worktrees, build targets and containers you own.

## Ready-to-merge queue

Use one line per PR:

```text
repo | #PR | short head | closes #... | risk | review result | CI | blocked by / decision
```

Group entries by repository and put the recommended merge order first. A PR stays in the queue when its CI is pending, review is unfinished or its stack base is unmerged.

## When the maintainer returns

Report the queue in merge order. For each PR give the one-line summary, the review and CI result, the risk or breaking change, and a recommendation. Wait for explicit approval before merging. Once a PR is approved, merge it, verify the merged state and tree, close the issues that the PR closes, and update the queue.
