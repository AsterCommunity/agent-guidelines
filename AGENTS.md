# agent-guidelines agent entry point

This repository is the source of truth for AsterCommunity's agent rules: what implementation, review and coordination agents read, the working modes, brief templates and the review skill. Any agent working in this repository reads this file first, then the files below as needed.

1. **`engineering-standards.md` — wins over every other file on conflict.** Briefs and this file may add rules; they may never subtract.
2. `common-rules.md` — procedural rules in force: Git/PR safety, validation, review thresholds, GPG, containers, shell pitfalls; one-line incident history under Lessons.
3. `modes/` — lead / fast-fix / safe fast-fix / AFK / stacked PRs; required reading for leads and coordinators.
4. `briefs/review-agent.md` — the read-only substitute-review protocol (a stand-in for one CodeRabbit round).
5. `adoption/subagent-rules.example.md` — the skeleton a product lead fills in for each sub-agent.
6. `skills/aster-project-review/` — the external engineering-review skill (SKILL.md + LaTeX template).

## Rules for changing the rules

- **Keep the repository neutral**: never write "decided by X on date D" attributions — refer to decision-makers by role (org owner / main / lead); never name externally reviewed projects; never write machine-local paths, use repo-relative paths.
- Prefer a mechanical guard for every new rule, in the order compiler > clippy/lint > CI guard > docs/review; a contract with no guard counts as a nit or worse in review.
- The contents of `runtime/`, `review-packets/` and `decisions/` stay **out of git**; each keeps only a stub README describing its purpose and format (`review-packets/` holds Forge-specific per-crate review packets — format documented in its stub). Never `git add` their contents.
- `skills/aster-project-review/` is the single source of truth: the same-named skill under `~/.claude/skills/` is a symlink into this repository. Edit the skill only here, and bump SKILL.md's `version` in the same change.

## Hard lines

- Every commit is GPG-signed, with an English conventional-commit message and no AI attribution anywhere.
- Never merge, never push to the default branch: the org owner merges, or applies `Review: Human Approved` for the coordinator to merge.
- No personal identity information in public text; keep security-vulnerability wording neutral.
- Changes to the LaTeX templates (`skills/aster-project-review/template.tex` and `template.zh.tex`) must pass a clean `tectonic` compile before being committed.
