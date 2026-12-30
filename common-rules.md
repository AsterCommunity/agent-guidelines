> **Read `engineering-standards.md` (same directory) first. It is the consolidated standard and wins over any line below that it contradicts.**

# Common rules

Rules in force, grouped by concern. Historical incidents live in one-line entries under **Lessons** at the bottom; every lesson carries a keyword, and the matching rule in the body cites it. Don't turn a lesson into prose — if it matters, it has (or gets) a guard.

## Reading before work

Read the repo root and crate `AGENTS.md`, the Forge RFCs (`docs/src/content/docs/en/rfcs/`), the design-alignment ledger (kept under `runtime/`, not in git — including its "Superseded, must NOT be implemented" table), and the shared review rules in the org automation repo (`aster-automation`, path `contracts/review/{rust,tests,cargo,workflows}.md`).

## Code rules

- **API**: only the best API, never near-duplicates (search Forge first). No compat shims or aliases (pre-1.0; the CHANGELOG states each break). Facade/intent APIs; entities crate-private.
- **Errors**: structured; no `#[error(transparent)]` over driver errors; no message-text classification; fail fast at startup, degrade only at runtime, and an explicit fallback is chosen by the caller.
- **Code**: no tuple-arity macros; no `Box` to silence lints (`#[expect(…, reason)]` only); one file per module, no large inline `mod`; English comments and conventional commits; no AI attribution.
- **DB**:
  - every compared, unique or fence column on MySQL uses `ddl::binary_key`;
  - new tables get schema snapshots on all three backends (`ASTER_FORGE_UPDATE_SCHEMA_SNAPSHOTS=1`);
  - unreleased migration entries are edited in place (RFC 0001 revision 4);
  - reverse-DNS domain names;
  - the clock is read inside the store after the lock (D1), through `aster_forge_db::clock::Clock` (`now(&held)` after a lock, `now_unlocked(WaitBound)` otherwise; a function that takes a lock takes `&TxnClock`), no new clock trait;
  - lock order: account → flow → mfa → cooldown → token → identity;
  - compared, unique and key string columns are byte-exact on MySQL (`utf8mb4_0900_bin`, never `utf8mb4_bin`); case-insensitive rules use a canonical key column.
- **Transactions**: write against the current API; every `_in` method takes `&impl aster_forge_db::InTransaction` (sealed), and SQLite write transactions begin with `BEGIN IMMEDIATE`. Lock-wait interleaving tests run on PostgreSQL/MySQL only; SQLite ordering is structural.
- **TLS**: any workaround of an upstream TLS gap carries `FIXME(TLS): …; remove when …`.
- **Migrations**: write new migrations with sea-query builders (`Query::update()`, `Table`, `Index`) through `manager.execute(..)`. Never write `execute_unprepared`. If sea-query cannot express a statement (a trigger, for example), report to main first; an approved one uses `execute_sql` with a comment saying why.
- **No test code in production code**: no `#[cfg(test)]` counters, statics, fields or statements inside production functions and types. Prove behaviour from outside. `#[cfg(test)] mod tests;` and the existing `pause_point!` hooks are fine.
- **Runtime recovery**: a failure while running heals by itself (capped backoff, reconnect, periodic reconcile) or is refused at startup; never "until restart". One bad input is set aside, not allowed to stop the rest. A component that must stop is the product's explicit choice and visible in a snapshot or health check.
- **API shape**: no hooks on shared types for one implementation; no rewriting a value (an error) after it was built — each implementation maps its own cases where the value is built. Protocol enums (OAuth 2.0 codes, HTTP statuses, SQLSTATEs) hold only protocol values and `Other`; the crate's own conclusions are separate variants. Function pointers before `Box<dyn Fn>`; a boxed closure needs a stated reason.

## Git and PR safety

- **Discipline**: commit WIP early, push your branch early. Never discard work with `git checkout --`, `git checkout HEAD -- <f>`, `reset` or `stash`; commit before mutation checks, and mutation-check committed code only.
- **Squash** relative to `git merge-base HEAD origin/<default>` (the default branch: `master` in Forge, Drive and Ygg; `main` in ACME and agent-guidelines), never with `reset --soft origin/<default>`; before every push check that `git diff --stat origin/<default>...HEAD` lists only in-scope files.
- Never delete a branch an open PR targets. Stacked PR titles end with `(stack from #N)`.
- **Conflicts: never rebase/force-push.** Run `git merge --no-ff origin/<base>`, resolve, and commit `chore: resolve conflicts with <base> (#<PR that caused them>, ...)` with one body line per file saying how it was resolved. Conflicting PRs get no CI, so do this promptly.
- **Never depend on `cd` in a multi-step git command.** Use `git -C <absolute path>` for every step. [lessons: bare-cd]
- **Worktrees are owned.** Never check out, commit or rebase in another agent's worktree. Keep all build outputs and worktrees inside the workspace directory: put new worktrees at `<repo>-wt/<branch>` under the workspace root (for example `AsterDrive-wt/feat/foo`), not under `.worktrees/` or `.claude/worktrees/`. [lessons: worktree-intrusion]
- **Never run `git gc`, `repack`, `prune` or `maintenance`** in any worktree; object stores are shared between worktrees. [lessons: shared-git-gc]
- **GPG signatures**: every commit is signed — merges, conflict resolutions, squashes, rebases, `git commit-tree` included. Never use `--no-gpg-sign`; `git commit-tree` ignores `commit.gpgsign`, so always pass `-S`. Before pushing, run `git log --format='%h %G?' origin/<default>..HEAD`; every commit you created must show `G`. If signing fails, stop and report.
- **Merges**: never merge, never push to the default branch. The org owner merges (or labels a PR `Review: Human Approved`, which main merges after checking the head).

## Validation

- Targeted tests on SQLite, PostgreSQL and MySQL (`DOCKER_HOST=<local docker socket>`); on macOS, run Linux-only sets explicitly and never claim "all sets passed" otherwise.
- **Name the sets**: run `uv run --locked scripts/ci/crate-test-plan.py --run <pkg> <set>...` naming every set you mean to run. A bare `--run <pkg>` runs only this host's sets — declared sets default to `os = ["linux"]`, so on macOS it silently skips containers, Redis and most named sets (it lists them on stderr as `note: … not run`). The report names the sets that actually ran and which were left to CI. [lessons: named-test-sets]
- Clippy on both toolchains, `--all-targets -D warnings`: `+stable` and the repository's MSRV (its `Cargo.toml` `rust-version`; `+1.95.0` in Forge, Drive and Ygg, `+1.99.1` in ACME; crate test sets run `toolchain = "msrv"`). Their lints differ — write `#[must_use = "…"]` where 1.95's `double_must_use` fires and stable's `must_use_candidate` doesn't. [lessons: msrv-only-clippy]
- **A change in a lower crate is validated in every crate above it**: when a PR changes `aster_forge_db`, `aster_forge_utils` or another widely-depended-on crate, run workspace clippy on both toolchains plus each dependent crate's test-plan feature combos (`--all-features` cannot build the workspace: TLS features are mutually exclusive). [lessons: lower-crate-lint]
- **Feature combinations**: a change to `#[cfg(feature = ...)]` code or imports is built with each feature alone (`--no-default-features --features <one>`), plus the combinations its dependents use. [lessons: feature-combo]
- Deterministic interleavings (pause points), mutation-checked; **a mutant counts as caught only by its own assertion** — a failure elsewhere (timeout, race, unrelated assertion) means "not shown"; fix the test and run again.
- **Build with `--locked`, like CI.** Without it cargo silently fixes an incomplete `Cargo.lock`, so a dependency added without lock entries passes locally and turns master red. A job that fails with "cannot update the lock file" is reported back: commit the lock change. [lessons: unlocked-lockfile]
- **Run every guard before reporting "ready"**: every `scripts/ci/check-*.py` the policies job runs, not a chosen subset — they need no Rust build, so run them yourself. Run guards by name, never by wildcard (`check-full-validation.py` and `check-results.py` are CI helpers, not guards; a wildcard picks them up and their exits are then not failures). [lessons: guard-subset, wildcard-guards]
- **Run the guard scripts before calling a head green**: they don't compile, so the implementer runs them locally, before the cargo runs count as done.
- **Update docs and CHANGELOG with the change**: before calling a head ready, update every doc the change makes stale (`docs/`, `developer-docs/`, route/config/error references, example configs, `AGENTS.md`) and the `Unreleased` `CHANGELOG.md` plus its paired translation in every language the repository keeps. Bilingual pairs change together with matching entries and facts; a missing translation or stale path is a finding, not a follow-up. Any behavior, API, configuration, CLI, release-artifact or user-facing UI change needs a CHANGELOG entry; otherwise state `No CHANGELOG entry: <reason>` in the PR body. Name the updated files in the report and run the docs build and doc guards. (engineering-standards §7)
- **Disk is shared by up to 8 agents**: check `df -h` before builds, one `target/` per worktree (`<workspace>/.target_dir/<name>`, deleted when your builds are done), and report if free space drops below 30 GB in Forge or 40 GB in a product.
- **Exit codes**: read a command's exit code into a variable on the very next line (`cmd; r=$?; echo "STEP name rc=$r"`). Never `echo "... $?"` after another command or a command substitution, and never judge a step through `| tail` or `| grep` — the pipe's status is the last stage's. Report an exit code only as that variable's value. [lessons: exit-code-pipe]
- zsh pitfall: an unquoted `$ids` is one argument — `docker rm -f -v $ids` fails wholesale, and `for f in $flags` loops break the same way; run such loops under `bash -c`. [lessons: zsh-word-splitting]

## Reviews and PRs

- **One local CodeRabbit round per PR**, recorded in a "Local review" section in the body.
- **Review source**: local CodeRabbit CLI first (`coderabbit review ...`). Remote CodeRabbit (the `Review: CodeRabbit` label or `@coderabbitai review`) is **only for auth PRs** — it spends the org's review credit; never add the label or post the command yourself, main decides. If a remote review has started, let it finish and use it; don't retrigger on later pushes.
- **Review substitute**: when the CLI quota is exhausted, don't retry in a loop — push and tell main "ready for review: <repo> <base>..<head>". Main runs an independent read-only review agent (same Major/Minor threshold; protocol in `briefs/review-agent.md`) and relays the findings. Product leads may run the same substitute with their own sub-agents.
- **Threshold**: count distinct root causes; same-cause findings with small fixes count as one; docs-only findings don't count. Stop and report to main if one round exceeds Major > 3 for the whole PR, or Minor > 5 × the number of issues the PR closes (a PR closing none counts as one).
- After about 3 review rounds on one mechanism, stop and step back: report to main with a structural redesign or a smaller scope with the limit documented, instead of another patch.
- **Review fixes that add real code get a second review**: new mechanisms or more than about 200 implementation lines — tell main before calling the PR ready.
- **A review fix that adds a new mechanism goes into its own stacked PR.** Fixing inside the PR is fine when it changes what that PR adds; a new mechanism (dedicated connection, startup check in another crate, new public type) gets a follow-up PR with its own review. [lessons: oversized-fix-pr]
- **Opening PRs**: auth/security PRs need a remote CodeRabbit review and slots are scarce — push the branch, but don't open the PR until main says so.
- **CodeRabbit is opt-in**: nothing is reviewed remotely unless a PR carries `Review: CodeRabbit` (apply it before marking ready, only when main asks). After the org owner approves a PR merged without a remote review, apply `Review: Human Approved`; such PRs are merged by main (head unchanged, not draft, no conflicts).
- **Report** in four lines (what changed / product impact / risk / conclusion), starting with worktree / issue / boundary and the head SHA from `git rev-parse`. Name exactly what you ran and what you didn't — never "all tests pass".
- **Size**: fast-fix mode is the default (engineering-standards §1.8): one PR may close several issues, no fixed line cap; the PR body lists implementation vs test lines.
- **Safe fast-fix**: a fast-fix PR that must be green before merge — CI green on the final head and every required fmt, clippy and test check run locally on that head; see `modes/safe-fast-fix-mode.md`.

## Coordination

- **Forge API process**: (1) before implementing a Forge API, write sketches of the real product call sites into the issue or PR body and make sure every product can use the API as-is; (2) every doc claim is backed — "X uses this" has a test or example for X, "a helper follows" cites its tracking issue; (3) after a large Forge PR merges, main has the products compile against master through the consumer patch so gaps surface at once.
- **Breaking Forge merges**: main tells the product leads before bumping the consumer checkout; leads hold their stacks until they have adapted. [lessons: consumer-queue]
- **No nested spawning**: sub-agents never start their own agents or helpers. Only main and the product leads spawn, and they stay within the cap.
- **Build in your own session agent**, isolated per worktree; the dedicated build-agent queue is retired. [lessons: build-queue-protocol]
- **Relaunch after a restart**: an agent a session restart stopped and that can't be resumed is relaunched directly for the same approved work, including a lead's sub-agents; the replacement gets a transcript digest and commits the uncommitted files first. Never two agents on one branch; the limit of 8 code-changing agents stays. An agent the org owner stopped on purpose, or new work, still needs the org owner.
- **Product-repo merges (Drive, Ygg)**: nobody but the org owner merges there; the org owner reads every PR and decides the merge order first. Leads prepare the list: each PR, what it does, its state, and a proposed order.
- **Containers: remove only your own.** `aster-test-*` containers are reusable, with fixed names per hash — a container's uptime says nothing about whether it's idle. Remove a container only if it carries your worktree's checkout label (`com.astercosm.forge.test.checkout`): list with `docker ps -a --format '{{.ID}} {{.Label "com.astercosm.forge.test.checkout"}}'` and match your worktree path exactly (equal to the root, or the root plus `/`); remove with `docker rm -f -v` by exact name, never by name prefix, never named volumes, never `k8s_*`. Report a container count only from that command's output. A container whose checkout path no longer exists anyone may remove. Clean up after each job. [lessons: container-prefix-match, container-uptime, container-count-lying, container-volumes, container-sprawl]

## Rebuilds and re-reviews after a stack moves

- A rebase or master merge whose result is tree-identical to "old head merged with the new base" needs no build and no review.
- A conflict resolved by hand, or a semantic conflict (e.g. a schema snapshot that changes because of what master brought in), needs a build of what it touches.
- A new feature or behaviour change needs a review.
- The PRs stacked above get the same treatment only as far as the change reaches them.

## Lessons (historical incidents — one line each; the matching rule cites the keyword)

- **named-test-sets**: #824/#823 — reports claimed PG/MySQL runs that never executed because sets weren't named; master's audit containers set went red.
- **guard-subset**: #417 — "ready" reported after only two guards; master's error-types guard went red after merge.
- **wildcard-guards**: #788 — a wildcard loop swallowed CI helpers' usage exits, so a broken guard list looked green.
- **unlocked-lockfile**: #515 — cargo silently patched an incomplete lockfile; a dep added without lock entries passed locally, master went red.
- **lower-crate-lint**: #846 — shrinking db's futures left a stale `#[expect(clippy::large_futures)]` in tasks; only db and auth were linted.
- **feature-combo**: #508 — an import unused under one feature alone turned master red through middleware.
- **msrv-only-clippy**: #571 — account-kernel PRs checked on stable only; master's auth MSRV sets went red.
- **exit-code-pipe**: a guard loop printed `$?` of `basename`, every guard showed 0, and a file-length failure from #773 reached master.
- **zsh-word-splitting**: an unquoted `$ids` passed 15 container IDs as one argument; the cleanup silently kept them all.
- **container-prefix-match**: a #713 agent removed five containers belonging to auth agents by name prefix.
- **container-uptime**: removing "3-hour-old" containers broke a running PG suite — containers are reusable and attach by hash.
- **container-count-lying**: an agent reported "0 containers" for days while 10 were left; counts come only from the labelled listing.
- **container-volumes**: 226 anonymous volumes piled up (33 GB) — `docker rm -v`, never prune named volumes.
- **container-sprawl**: leftover containers reached 61 / ~9 GB before per-job cleanup became a rule.
- **oversized-fix-pr**: Forge #466 grew to 67 files because fixes kept landing in the same PR.
- **shared-git-gc**: concurrent gc on a shared object store destroyed reachable objects — commit WIP early, push early.
- **bare-cd**: a failed `cd` left the next `git fetch && git merge --ff-only` running in the main checkout and moved its local master.
- **worktree-intrusion**: a build checkout was left on a detached mutant commit inside an implementer's worktree; a follow-up commit landed on it. Never check out in someone else's worktree.
- **consumer-queue**: a breaking Forge merge mid-queue turned four queued product jobs into certain compile failures.
- **build-queue-protocol**: the 2026-12-08 dedicated build-agent queue (agent IDs, `BUILD repo=...` requests, serial queue, consumer-bump checks) is retired — build in your own session agent, isolated per worktree.
