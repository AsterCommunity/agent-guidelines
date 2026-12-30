# Engineering standards for AsterCommunity agents (2026-12-12)

Every implementation, review and product agent reads this file before its brief and follows it. It collects the settled decisions of the beta.1 rounds and what they taught us. It wins over older lines in `common-rules.md`, which stays as the procedural log (labels, history, and rules not repeated above). A brief may add to these rules. If a brief contradicts them, stop and ask main.

The org owner will review every Forge crate in person during beta.2. Write code that a careful human reviewer can read in one pass and agree with. **Over-design and code that's merely "patched until no finding is left" are the failures we see most often from agents.** Section 1 exists for that reason.

---

## 1. Simplicity first

1. **Smallest design that is correct.** Before you add a type, trait, generic, hook, feature, option or module, write down which real product call site needs it (AsterDrive or AsterYggdrasil `file:line`). No call site means you don't add it.
2. **Ask "can this be half the size?"** before every push, and answer it in the PR body. A dumber design that is enough beats a clever one.
3. **Delete before you fix.** When a mechanism attracts findings, first ask whether it needs to exist at all, or whether an existing type or mechanism already covers it. Reuse existing types: for example, #728 reused `CursorPage` instead of adding `Page<T, C>`.
4. **A review fix never grows a new mechanism silently.** A fix that adds a new public type, trait, error variant family, table column, background loop or guard rule is reported to main before you push. Main decides whether it belongs in the PR, a stacked PR, or nowhere.
5. **Three rounds on one mechanism means stop and step back.** Don't add a fourth layer. Report to main with two options: a structural redesign, or a smaller scope with the limit documented. Recent warning signs: #710 grew to ~3.8k implementation lines over five rounds, and #726's guard grew a three-valued evaluator, atom enumeration and path following.
6. **Guard against mistakes, not malice.** Compile errors, startup refusals and CI guards stop realistic mistakes and the usual patterns. They don't chase contrived bypasses; review covers those. Each guard states its scope in its doc.
7. **No speculative backends or options.** An optional backend, compatibility path or configuration knob exists only when a real product uses it.
8. **Fast-fix mode is the default.** In every repository, one PR may close several issues, bundled by theme or crate. The body says `Closes #a, closes #b…` and has one section per issue with its own changes, acceptance and mutation checks. There's no fixed line cap. The body lists implementation and test lines. Every issue's acceptance items still have to be met, the review threshold still counts root causes, and the org owner still approves every merge. Split a PR only when the parts conflict, review needs a different reviewer, or the org owner asks. When the PR must pass CI before merge and every fmt, clippy and test check must be run on the final head, use safe fast-fix mode (`modes/safe-fast-fix-mode.md`); plain fast-fix allows CI to lag.

## 2. What belongs in Forge

- **The scope test is: product-independent and hard to get right** (protocol engines, OS abstractions, correctness mechanisms). "Two products use it" is not the test.
- **Protocol and security correctness belongs to Forge**. If a threat-model row or an RFC holds only when a product gets a detail exactly right, Forge owns that detail. Examples: cookie name, prefix, attributes, lifetime, reading and clearing; CSRF checks; link URLs and token placement; trusted-proxy address resolution; `no-store` on token responses; identical answers where enumeration matters. The product keeps product semantics: who may do what, wording, and which providers to enable. Beyond that it only copies headers, passes raw input and maps typed answers.
- **Product glue that re-implements such a detail, or that already differs between Drive and Ygg, is a finding.**
- **The product surface is thin.** Forge's internal mechanisms (lock stages, witnesses, typestate) stay inside, and product code never names a lock-stage generic. Products implement only the hooks and mails their features can call.

## 3. API rules

- **One best API.** No near-duplicates, twin constructors (`foo` / `foo_with_x` / `foo_after`), shims, aliases or deprecated paths. When a better design exists, replace the old one and migrate every caller. Before 1.0, a breaking change is fine; the CHANGELOG states each break.
- **Consumer first.** Before implementing, write sketches of the real Drive and Ygg call sites into the issue or PR body. After the merge, the products compile against master.
- **Every public item names its call site.** Run `uv run --locked scripts/ci/public-api-count.py <crate> --base "$(git merge-base origin/master HEAD)"` (#731, on master since 2026-12-12) and put the delta under "Adoption cost (#691)".
- **Enums over bools** for any value with domain meaning (#687): parameters, returns and fields that are not persisted columns. Name variants for the answer (`Claimed` / `NotClaimed`, `Exists` / `Missing`). Add `#[must_use]` where ignoring the value is a bug. A variant name never collides with prelude names (`CommitRisk::Clear`, not `None`). No `Default` on a risk-like enum.
- **Typed errors.** Each implementation maps its own cases where the value is built; never rewrite an error afterwards, and never classify by message text. Products match exhaustively, so don't add `#[non_exhaustive]` to escape that: a new variant is a breaking change and is listed as one. A bug in the product's registry or configuration is a registry or startup error, never the validation error a product maps to 400 (#714).
- **No third-party types in public signatures** unless they are the point of the crate. Use a Forge newtype (#729: `String` headers, not `cookie::Cookie`).
- **Function pointers before `Box<dyn Fn>`.** A boxed closure needs a stated reason.
- **No hooks on shared types for a single implementation.** Protocol enums hold only protocol values plus `Other`.
- **Lists:** `aster_forge_api::CursorPage` is the one page shape: `items`, `total` and `next_cursor`, read in one snapshot. The page size is an `aster_forge_api::PageLimit` (built once, in the handler, from the request and the endpoint's maximum; a store tightens it with `at_most`), and `cursor: Option<&C>`. The exception is `AccountStore::page_in` + `count_in` (#504).
- **Identifiers** use reverse DNS (`com.astercosm.<product>.<x>`) through `ReverseDns`.
- **Configuration TOML toggles stay `bool`.**

## 4. State and correctness

- **Every state machine is explicit and public:** a State type, an Event type, one pure `next()` returning the new state and its effects, and one executor that applies them. Docs tables are generated from `next()`. Invariant tests run over every state × event pair. A transition hidden as an `if` on stored fields is a defect; fix it by rewriting the mechanism, not with a patch.
- **Fail fast at startup** with an actionable error (bad configuration, weak keys, schema drift, a feature that needs mail while mail isn't configured). **Heal by yourself at runtime** with capped backoff, reconnects or a periodic reconcile, and never "until restart".
- **Products put availability first; Forge handles the extreme edge cases**. Where availability and correctness trade off (authentication, attempt buckets, Redis-down fallbacks), Forge has no `Default`: the product constructs the policy explicitly and makes the choice. Products choose availability explicitly, so Drive and Ygg pass `GcraFallback::Local` for their rate limits and attempt buckets: a Redis outage is an extreme case, and the product keeps running per instance.
- **Bad data is set aside, bounded and visible.** One bad row or input never stops the rest, and it can't starve healthy work. Count it, WARN once per namespace, and readmit it when fixed (#710).
- **Clocks.** Read the wall clock after taking the lock (D1). Use `Instant` for durations, and saturate wall-clock differences. Leap seconds are clamped at the source.
- **Locks.** Lock order is account → flow → mfa → cooldown → token → identity, and accounts in ascending id. Any wait outside the order is listed on `AuthTxn` ("Waits outside the order") with its rule: the database breaks the cycle and the caller gets a retryable error. Writes to several rows go through `KeyOrdered`. The exemption is one statement that writes one row by its full primary key, optionally fenced, run on its own (#543).
- **Databases.**
  - Every compared, unique, key or fence column on MySQL is byte-exact (`ddl::binary_key`, `utf8mb4_0900_bin`).
  - Use the size classes `ddl::short_text` / `ddl::large_text`. Free text goes through `FreeText`. Caps are checked before anything is written, with a typed error, and alike on all three backends.
  - A locking read of a missing key locks nothing: Forge's write transactions run at READ COMMITTED on PostgreSQL and MySQL (#799), so there is no gap lock to lean on. To lock a row that may not exist yet, use `ensure_locked` / `insert_locked`, never a locking read followed by an insert.
  - Never bind unbounded id lists; respect `bind_limit`.
  - An unknown commit outcome is not a failure.
  - Unreleased schema entries are edited in place, and snapshots are regenerated on all three backends.
- **Security text.** Public issues, commits and PRs stay neutral about vulnerabilities. Product auth vulnerabilities are fixed through Forge adoption. Only the org owner adds or rewords threat-model rows. You may update a row's test names or identifiers to follow the code.

## 5. Tests

- Test behaviour from the outside. **No test code in production code**: no `#[cfg(test)]` fields, statics, statements or `use` swaps (the #490 guard enforces this; `pause_point!` is the sanctioned seam).
- **Every new rule gets a mutation check** that is caught by its own assertion. A failure somewhere else doesn't count.
- Stores run on SQLite, PostgreSQL and MySQL. Races use deterministic interleavings (pause points, lock-wait observation), never sleeps.
- **Every doc claim is backed** by a test, an example or a tracking issue.
- Test files obey the 1000-line limit too; split them by related group.
- Prefer a few precise tests over many shallow ones. A test that can't fail when the code is wrong is worse than none.

## 6. Code style

- One file per module, with tests in `x/tests.rs`. No large inline `mod`. Files stay at or under 1000 lines.
- No tuple-arity macros; prefer builder chaining.
- **No `Box` or allocation to silence a lint.** Use `#[expect(lint, reason = "…")]`; `allow` is forbidden. The 15 panic-class lints (#688) hold; test files take a file-level `#![expect]`.
- English comments that say why, not what. Conventional commits in English, with no AI attribution anywhere.
- Logging uses `tracing` only. It never logs secrets, addresses, identifiers or raw input.

## 7. Process

- **Git.**
  - Every commit is GPG-signed (`%G?` = `G`), including merges, squashes and `commit-tree -S`.
  - Never run `gc`, `repack`, `prune` or `maintenance`. Never use bare `stash`, `reset --hard` or `checkout --` on work. Commit WIP early and push early.
  - Resolve conflicts with a signed merge commit, `chore: resolve conflicts with <base> (#PR…)`. No rebase and no force-push, except to restack after a base PR was squash-merged.
  - Stacked PR titles end with `(stack from #N)`.
  - Never hand-type a full SHA; take it from `git rev-parse`.
- **Never merge.** The org owner merges, or labels a PR `Review: Human Approved` and main merges it after checking the head. Only the org owner merges in Drive and Ygg.
- **Review threshold.** Count distinct root causes. Same-cause findings with small fixes count as one, and docs-only findings don't count. Stop and report to main if one round has Major > 3 for the whole PR, or Minor > 5 × the number of issues the PR closes (a fast-fix PR closing three issues stops above 15 Minor; a PR closing none counts as one).
- **Validation before calling a head ready:**
  - `cargo fmt --all -- --check`;
  - clippy `-D warnings` on `+stable` and the repository's MSRV (its `Cargo.toml` `rust-version`: `+1.95.0` in Forge, Drive and Ygg, `+1.99.1` in ACME), for every feature alone and the combinations the test sets use;
  - the touched test plans, checking each plan's own exit code (never `| tail`);
  - every `scripts/ci/check-*.py` (runtime isolation last), and `uv run --locked scripts/ci/crate-test-plan.py --check`;
  - the docs build.
- **Docs and CHANGELOG move with the change.** Before calling a head ready, update every document the change makes stale: the `Unreleased` `CHANGELOG.md` and its translation pair (`CHANGELOG.zh.md`), the user docs (`docs/`), `developer-docs/`, route, configuration and error references, example configs, and the repository `AGENTS.md` when its architecture, commands or rules changed. Any change to behavior, API, configuration, CLI, release artifacts or user-facing UI gets an `Unreleased` CHANGELOG entry in every language the repository keeps; if no entry is needed, say why in the PR body (`No CHANGELOG entry: <reason>`). Bilingual docs change both languages in the same PR and keep the same entries and facts; a missing translation, a stale path or a removed identifier left in one language is a finding, not a follow-up. Follow `docs-writing.md` for docs prose. A PR that leaves required docs or the CHANGELOG stale is not ready; run the docs build and doc guards, and name the updated docs and CHANGELOG files in the report (or state why none changed).
- **Report** in Chinese to main. Lead with the worktree, issue and boundary. Then: what changed, product impact, risk, exit codes, head SHA. Name anything you skipped.

## 8. Shared machine

- Use one `CARGO_TARGET_DIR` per worktree, under `<workspace>/.target_dir/<name>` (relative to the workspace root), with `CARGO_INCREMENTAL=0` and `CARGO_BUILD_JOBS=6`. Build only the crates you touch. Delete your target after pushing.
- Keep all build outputs and worktrees inside the workspace directory. New worktrees live beside the repos at `<repo>-wt/<branch>` under the workspace root (for example `AsterForge-wt/feat/foo`), not under `.worktrees/` or `.claude/worktrees/`.
- Check `df -h /` before every build. Forge stops below 30 GB and products below 40 GB; tell main.
- **Containers:** remove only the ones carrying your own `com.astercosm.forge.test.checkout` label (`docker rm -f -v`). Never remove by name prefix, and never prune named volumes.
- Run shell loops under `bash -c`, because zsh doesn't word-split.
- Never touch `~/Library/Caches`, toolchains or other users' files without the org owner.

## 9. Lessons that cost us (don't repeat them)

| Incident | Rule it produced |
|---|---|
| A concurrent `git gc` emptied the shared object store (12-07) | No gc in any worktree; push early |
| An agent removed five other agents' containers by diffing names (12-11) | Remove by checkout label only |
| Master turned red after two auth PRs merged one after another (12-11) | After merges, compile on the new master; stacked PRs re-validate |
| `\| tail` hid a failing test plan | Check each plan's own exit code |
| An `--amend` without `-a` shipped placeholder text (#722) | `git status` is clean before every push |
| A "set aside in memory" design for bad rows starved lanes, overflowed bind limits and needed a restart (#710) | Bad data is bounded, persistent and visible, and the predicate is only an optimization |
| A guard was patched three times for bypasses (#726) | State the guard's scope; stop chasing contrived bypasses |
| Cookies were left to products, and a 9th sign-in got stuck (#727 → #729) | Protocol correctness belongs to Forge |
