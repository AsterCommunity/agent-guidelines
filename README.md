# Agent guidelines

The rules the AsterCommunity org hands to its coding agents — implementation, review, and coordination. They encode how we run multi-agent engineering rounds on the Forge, Drive, Yggdrasil and ACME codebases: what an agent must read before touching code, how work is validated and reviewed, and which working modes a lead or coordinator uses. (中文说明: [README.zh.md](README.zh.md))

One file wins on conflict: `engineering-standards.md`. Product repo `AGENTS.md` files only add product, architecture and command detail; they never override it.

## Reading order

| File | Who reads it | What it covers |
|---|---|---|
| `engineering-standards.md` | **every agent, first** | the consolidated code and process standard (simplicity first, Forge scope, API, state, tests, style, process, shared machine, lessons) |
| `common-rules.md` | every implementation agent | Git/PR safety, validation, review thresholds, GPG, containers, shell pitfalls |
| `docs-writing.md` | every agent writing or rewriting product docs | the docs voice standard distilled from the Drive docs (reader-task framing, voice rules with examples, page patterns, homepage order, zh/en sync) |
| `modes/` | leads and coordinators | working modes: lead, fast-fix, safe fast-fix, AFK, stacked PRs |
| `briefs/review-agent.md` | read-only substitute reviewers | stand-in for a review round: severity, raw counts, threshold |
| `adoption/subagent-rules.example.md` | product leads (Drive, Ygg, ACME) | skeleton for the per-product rules handed to each sub-agent |
| `TODO/` | anyone | proposals not yet adopted |
| `skills/aster-project-review/` | review leads | reusable skill: full external engineering review of any project, with a LaTeX report pipeline |

## Skills

- [`skills/aster-project-review/`](skills/aster-project-review/SKILL.md) — an end-to-end pipeline for reviewing an outside project against the Aster standard: recon, parallel read-only evidence agents, severity adjudication, and a compiled (tectonic) Chinese-language LaTeX report plus a checkable fix list.

## Local-only directories

Three directories hold campaign-specific material and are kept out of git; each contains a stub `README.md` so the layout survives a fresh clone:

- `runtime/` — scratch for running agents: build logs, patch configs, command transcripts.
- `review-packets/` — per-crate review snapshots for the Forge beta.2 crate-by-crate review (one `<crate>.md` + `<crate>.items.md` pair per crate; format documented in its stub).
- `decisions/` — decision records referenced by round-specific briefs. The durable rules they produced already live in the standards files.

## License

This repository's content is licensed [CC-BY-4.0](LICENSE) (Creative Commons Attribution 4.0 International).
