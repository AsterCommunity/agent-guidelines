# Idea: a unified agent-status / build-queue CLI

> Status: idea record. No settled design, no implementation yet.
> Goal: every agent working on the Aster codebases reports status through one CLI; humans and main read the build queue and agent status from the same CLI.

## Why (pain points from the beta.1 migration rounds)

- **The build queue is invisible.** The build agent runs serially, but the queue lives only in its own context. Implementation agents learn "you're second" from a reply; main and the org owner never see the whole picture.
- **Progress is hand-estimated.** When asked "what percentage are we at", main can only assemble a table from messages; the number is a guess.
- **Status only travels through messages.** An agent pausing on a background task emits a notification that says nothing but "waiting on build agent" — no structured state. The status of a lead's sub-agents is invisible to main.
- **Resource ownership is unclear.** Who owns a worktree, a target dir or a test container is carried by naming conventions and memory. This once caused a shared, reusable test container group to be deleted (`aster-test-*` names are fixed and reused; uptime says nothing about whether it's in use). Disk also fell below the warning line several times with no way to attribute usage.
- **Review/merge gate state is scattered.** Whether a PR passed review, the finding counts, whether the threshold was exceeded, which head local validation covered — all spread across messages.

## Sketch

One CLI (name TBD; `aster-agent` below). Agents and humans use the same commands.

### Agent reporting
```
aster-agent register --role impl|lead|build|review --repo AsterForge --issue 382 \
    --worktree <workspace>/AsterForge-wt-usernames --parent <lead-id>
aster-agent status <state> --note "..."   # state: working | waiting-build | waiting-review | blocked | ready | done
aster-agent pr --number 382 --head <sha>  # link PR and current head
aster-agent review --round 2 --major 1 --minor 1 --nit 3 --source coderabbit|agent|local
aster-agent done
```

### Build queue (replaces "SendMessage the build agent")
```
aster-agent build submit --repo AsterYggdrasil --sha <full sha> [--priority] -- <cmd> ...
aster-agent build next            # build agent claims the next job
aster-agent build result <job> --status pass|fail --log <path> --summary "..."
aster-agent build wait <job>      # implementation agent blocks on the result
```

### Views (for the org owner and main)
```
aster-agent ps        # all agents: role, repo, issue/PR, state, last heartbeat
aster-agent tree      # main → lead → sub-agent hierarchy
aster-agent queue     # build queue: running, queued, estimated wait
aster-agent prs       # PR gates: head, review rounds and counts, validated head, mergeable?
aster-agent resources # worktrees / targets / containers / disk, attributed per agent
```

## Key points

- **Label resources.** Test containers get docker labels at start, e.g. `com.astercosm.agent=<id>`, `com.astercosm.job=<job>`. Targets and worktrees are registered at `register` time. Cleanup removes only by ownership, replacing "guess by uptime" entirely.
- **Heartbeats and stale detection.** Every status change is a heartbeat; agents silent too long are marked stale and handed to main.
- **Progress becomes computable.** Each task is a fixed stage sequence (implement → local validation → review → fixes → merge); percentages come from stages, not guesses.
- **Gates become machine-readable.** Rules like "over-threshold review must stop" and "verify the head before merging" become CLI checks: `aster-agent prs` shows at a glance which PRs can merge. This follows the enforcement-order principle — what a tool can check shouldn't rely on prose.
- **Keep storage simple.** Single machine first: one SQLite file (e.g. `~/.local/state/aster-agents/state.db`), append-only events. Multi-machine or cloud later.

## Open questions

- Implementation language: Rust (dogfoods Forge, but possibly heavy for an internal tool) or a scripting language.
- Whether the build agent stays an LLM agent. If the queue and execution move to the CLI plus a plain daemon, the LLM only reads failure logs and writes diagnoses — much cheaper.
- Which repo hosts the CLI: this one, or the org automation repo.
- How it coexists with the existing messaging (SendMessage notifications): CLI owns state, messages own decisions and communication.
