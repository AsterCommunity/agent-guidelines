# Stacked PRs

Use a stack when change B needs change A, A is not merged yet, and B cannot be cut cleanly from the default branch. Stacked PRs are allowed in normal work and in AFK mode.

## Shape

- The bottom PR targets the default branch.
- Each PR above it targets the branch of the PR below it.
- The title of every PR above the bottom ends with `(stack from #N)`, where `N` is the PR it builds on.
- Keep each PR to its own concern. A review of the upper PR reads its diff against the lower branch, so unrelated edits make the stack harder to review.

## Merge and restack

Merge from the bottom up. Before merging, confirm the PR is still based on the branch you expect and its head is the reviewed head.

After a base PR is squash-merged:

1. Retarget the next PR to the default branch before deleting or moving anything. Do not delete a remote base branch; GitHub closes dependent PRs when the base branch disappears.
2. Restack the dependent branch with `git rebase --onto origin/<default> <old-base-tip> <branch>` and push with `--force-with-lease`.
3. Remove `(stack from #N)` from the title.
4. Update the PR body, checks and any new short head. Tell owners of PRs stacked above that the base moved.
5. Wait for the required CI on the retargeted head before asking for approval.

If the restack has conflicts, resolve them in the rebased branch and explain the resolution in the PR. Use a signed merge commit for an ordinary non-stack PR; `rebase --onto` is for restacking after a squash merge.

## CI and review

A stacked PR may not run required branch CI while it targets a feature branch. Run local validation on the stack and say what ran. After retargeting, wait for CI before merging. Each PR still needs its own review and approval.

## Cleanup

Do not delete remote branches after merges. Remove only your own local worktrees and branches once the stack is finished or retargeted, and never delete a branch that another open PR still uses as its base.
