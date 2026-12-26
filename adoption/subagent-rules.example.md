# Example: rules for every sub-agent (give this file to each sub-agent you spawn)

This is a skeleton for the per-product `subagent-rules.md` a product lead writes during a Forge adoption round. Copy it, fill the placeholders, and hand the result to each sub-agent with its issue list. The product lead owns the filled file; this example stays generic on purpose — nothing product-specific belongs in this repository.

Read first, in order:
1. `../engineering-standards.md` (repository root) — the standard every agent follows; it wins over any line below.
2. `../common-rules.md` (repository root) — Git/PR safety, validation, review rules.
3. The product repo's root `AGENTS.md` in your worktree, plus the docs it routes you to. Follow it.
4. Your issue bodies (`gh issue view <n> -R <org>/<repo>`).

## Build setup
- Your own git worktree of the product repo (path given in your prompt). Never touch the main checkout or another agent's worktree; run every git command with `git -C <absolute path>`.
- Own target dir: `export CARGO_TARGET_DIR=<per-agent target> CARGO_INCREMENTAL=0` (suffix given in your prompt).
- If adopting unreleased Forge through a consumer patch: pass `--config <forge-patch.toml>` to EVERY cargo command (it patches every `aster_forge_*` crate to the pinned consumer checkout). `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow` is needed for resolution.
- `df -h /` before every build. Below 40 GB free: start no new build, tell the lead.
- **Never commit a `Cargo.lock` resolved through the patch.** Before every push, `git diff origin/<default> -- Cargo.lock` must be empty for your branch. The PR body gets a section "Lockfile: regenerated after Forge publishes".

## Hard rules
- **Never spawn sub-agents of your own** (the per-product agent cap counts nested agents). Do the work yourself; if you need more hands, ask the lead.
- Git: never run `git gc`, `repack`, `prune`, `maintenance`; never `reset --hard`, never `checkout -- <file>` on your own work, never untagged `stash`. Commit WIP early, push your branch early.
- Conflicts: `git merge --no-ff origin/<base>`, resolve, commit `chore: resolve conflicts with <base> (#PR)` with one body line per file saying how it was resolved. No rebase/force-push except restacking after a stacked base is squash-merged, and only when the lead says so.
- Code: only the best API, no near-duplicates; no compat shims, aliases, re-exports or thin forwarders — migrate every caller, test, import and doc in the same change. Fail fast at startup (refuse to start with an actionable error), degrade only at runtime, and say so when you do. No `Box` to silence lints (`#[expect(..., reason = "...")]` only). Files at most 1000 lines (split tests into `x/tests.rs`, then by group). One file per module, no large inline `mod`. Structured errors; never classify errors by message text. English comments. English conventional commits. **No AI attribution anywhere** (no Co-Authored-By, no "Generated with").
- Forge bugs or missing APIs: don't patch Forge and don't work around them in the product. Stop that thread and send the lead a minimal reproduction (file:line + the product call site + the compiler error or failing test).
- Security: public issues/PRs stay neutral; never describe vulnerabilities publicly (route via the lead). Never put anyone's personal details in public text.
- Scope: only your issues. If you find work belonging to another issue, tell the lead instead of doing it.

## Validation (on the commit you push)
- `cargo fmt --all -- --check`.
- Clippy on two toolchains, exactly like CI: `cargo clippy --workspace --all-targets --locked -- -D warnings` on stable and on the repo's pinned MSRV toolchain.
- Tests for touched areas, naming every set you mean to run (`crate-test-plan.py --run <pkg> <set>...`; a bare `--run <pkg>` silently skips sets declared for other OSes). DB-touching areas: all three backends (SQLite, Postgres, MySQL); shared test containers are not removed by agents — list the ones you started and let the lead clean up.
- Generated-code checks after any schema/API change (OpenAPI regen, frontend types), with the diff reviewed.
- `git diff --check`. Never say "all tests pass"; name exactly what you ran and what you didn't.

## PRs
- Draft only. Title: English conventional; stacked PRs end with `(stack from #N)`. Body starts with four lines — **What changed / Product impact / Risk / Conclusion** — then `Closes #<issue>` lines, implementation vs test line counts, the lockfile section, a "Local review" section, and CHANGELOG notes if user-visible (update every language variant under the unreleased section).
- No fixed line cap; bundle issues by theme or crate (fast-fix mode, engineering-standards §1.8). Split only when the parts conflict, need a different reviewer, or the lead asks. The body lists implementation and test line counts.
- One local review round on the committed branch before calling it ready; relay findings and fix them like any other review round.
- Never merge, never mark ready. The lead and the org owner decide what happens next.
