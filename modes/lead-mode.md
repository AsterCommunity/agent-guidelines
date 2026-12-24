# Lead mode

One domain lead owns a body of work. The lead breaks it into pieces, starts sub-agents for independent pieces, integrates their branches and reports finished PRs to the coordinator.

## Roles

| Role | Owns |
| --- | --- |
| Coordinator | Assigns the domain and issue list, checks every PR, runs the review and CI gates, asks the maintainer for approval, merges after approval |
| Lead | Scope, decomposition, worktrees, sub-agent assignments, integration, PR bodies, status reports |
| Sub-agent | One bounded task, its branch and worktree, local checks, a report back to its lead |

The coordinator and the lead are the only roles that start agents. A sub-agent does not start another agent. If a sub-agent needs help, it asks its lead.

## Limits

- A product lead may run at most 5 sub-agents at once. Read-only review agents do not count toward the limit.
- ACME keeps its separate cap of at most 3 code-changing sub-agents at a time.
- A running sub-agent that finishes, or runs out of context, can be replaced without raising the concurrent limit.
- One agent owns one branch and one worktree at a time. Use a separate build target per worktree (the build-agent protocol was retired on 2026-12-20).
- Only the coordinator or lead spawns agents. A stopped agent on already-approved work is relaunched for the same work. An agent the maintainer stopped by hand, or new work, needs the maintainer's word first.

## Brief for a lead

Give the lead the issue list and the boundary: repository, crates, files or modules it may change, what is out of scope, the base commit and any existing branch. The lead should also have the shared rules, relevant design documents and the validation expected for that risk level.

Each lead report to the coordinator carries:

- the PR number and short head commit;
- the issues the PR closes;
- a short summary of the change and the diff size;
- what was reviewed, by whom, and the result;
- what validation ran, on which commit, and what did not run;
- current CI state;
- open questions or decisions for the maintainer.

Sub-agents report to the lead in the same form. The lead combines their reports and opens or updates the PR.

## Hand-offs

- The coordinator sends review findings and CI failures to the lead. The lead decides how to split the fixes and sends one consolidated report back.
- If a sub-agent discovers a change in another repository, a shared API problem or a new mechanism, the lead raises it with the coordinator before widening the PR.
- A lead may reorder work inside its domain, but it cannot merge a PR or skip a gate. When a stack is involved, the lead tracks the base and every dependent branch.

## Example

An ACME lead takes three related issues. It keeps one worktree for the shared change and may start two code sub-agents for independent parts. Each sub-agent pushes its branch and reports to the lead. The lead combines them, runs the local review and full validation, opens the PR and reports the short head to the coordinator. If the review finds three distinct Minor root causes, the lead fixes them in one batch. If it finds four Major findings, the lead stops and reports to the coordinator instead of patching further.
