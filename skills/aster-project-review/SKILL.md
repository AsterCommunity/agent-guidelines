---
name: aster-project-review
description: "Review any project against the Aster engineering standards and produce a compiled Chinese-language LaTeX report (tectonic). 触发词:审查这个项目、用 Aster 标准评价、工程评审、对照 Aster 标准、写审查报告、aster-project-review。Supports parallel recon agents and single-contributor attribution analysis."
version: 1.1.1
---

# Aster Project Review — external engineering-review pipeline

A strict review of any third-party project against the Aster engineering standards, producing a compilable Chinese-language LaTeX report. Both scales have been exercised: a single repository and a four-repository suite run in parallel.

## Inputs and baselines

| Item | Location |
|---|---|
| Baseline 1 (authoritative standard) | this repository, `../../engineering-standards.md` (if the skill is installed elsewhere, clone this repo and use the same version) |
| Baseline 2 (procedural rules) | this repository, `../../common-rules.md` |
| Report LaTeX template | same directory as this SKILL.md: `template.tex` (default, English placeholder samples) or `template.zh.tex` (Chinese-report variant) |
| Compiler | `tectonic` (recommended; the template's first line is `% !TEX TS-program = tectonic`) |

External-review declaration: the report is an **external comparative assessment**, not a review of an Aster repository, and does not imply the reviewed project is part of AsterCommunity — the evidence box must state this.

## The core Aster standards (check every finding against these)

1. **Fail-fast**: startup validation failures must refuse to start with an actionable error; silently swallowed errors, silent degradation and silent defaults are defects. Degradation of a running service must be explicit and observable.
2. **Explicit state machines**: State / Event / pure `next()` / Effects; state changes scattered across `if` chains are defects.
3. **No dual tracks**: no thin compat layers, forwarders, or old-and-new paths side by side; keep only the best API. Adjudication rule: when a same-semantics helper exists and one call site hand-rolls a duplicate (e.g. the same HTTP response contract encoded independently twice), that is a **minor**, not a nit — dual tracks always drift. Conversely, a hand-rolled path that is necessary (no existing helper, or reuse would be inappropriate) and has a single concentrated call site (nothing parallel, no drift surface) is not reported.
4. **Structured parsing**: structured data goes through structured APIs; fragile string concatenation or regex parsing is a defect.
5. **Clocks**: wall-clock time only for persisted timestamps; elapsed time uses a monotonic clock.
6. **Test boundaries**: no test code in production code; test claims must be reproducible (scope, environment, skips all stated).
7. **Error handling**: uniform wrapping, propagated upward with context; ignored errors and bare panics are defects (judge by language convention).
8. **Databases**: parameterized queries, tenant isolation, idempotency keys; append-only migrations.
9. **File size**: a file over 1000 lines is a defect (the Aster hard line); if the reviewed project has a stricter contract of its own (e.g. Go 800 lines), hold it to that.
10. **Documentation drift**: where README/docs/AGENTS.md/CLAUDE.md claims disagree with the implementation, name the sentence and the file:line — claim falsification is a mandatory section.
11. **Security**: keys/certs/tokens never in the repo, logs, or git; injection protection; every hop of the auth chain verified; `:latest`-only deployments, no rotation, and mocks leaking into production rendering are all major.
12. **Guardrails**: compiler > clippy/lint > CI guard > docs/review; CI not running tests is major. Benchmark/performance CI is not a review requirement: a manually triggered performance workflow and criterion benches not wired into CI are not defects and don't enter the fix list.

Severity: **major** = a real defect / security / correctness problem / falsified claim; **minor** = a contract violation with mitigation; **nit** = style. Findings must be real and evidenced — never padded; every finding carries file:line, a verbatim quote, and a failure scenario.

## Review intensity levels

The requester may pick a level; the default is **strict**:

- **Strict (default)**: full comparison against all twelve rules above; applies to internal projects too — wording never softens because the repo is "ours".
- **Strictest (on explicit request)**: on top of strict —
  - Wording unbound: verdict boxes and findings sections may be blunt and unforgiving; for internal projects especially, name the problem and the file without "understandable given…" cushions.
  - Severity ratchets up: major findings with mitigations that don't remove user reachability don't downgrade; minors sharing one root cause beyond three occurrences escalate to major (systemic failure).
  - For every dimension additionally ask "does a mechanical guard enforce this" (compiler / lint / CI / guard script); a contract clause with no guard starts at nit, and three of a kind escalate to minor.
  - The recon-agent brief states the level explicitly: strictest, blunt wording allowed, severity ratcheted, no padding but nothing overlooked.

## The pipeline

### Stage 0: read the baselines and the template
Read both baseline files plus the template tex — `template.tex` by default, `template.zh.tex` when the report body will be Chinese. The template is a skeleton: each section carries `% [FILL]` comments saying what goes there, and angle-bracket placeholders are replaced with real content. It guarantees the full structure: evidence box (HEAD / commit count / line counts / baselines / external-review declaration) → TOC → §1 what the project is (what it does right + six-dimension verdict table) → §2 the five engineering questions (each: evidence box + before/after code comparison + learning point) → §3 per-dimension review (grade boxes) → §4 the Aster-rules comparison table (rule / evidence / advice) → §5 falsified claims → §6 seven transferable practices → §7 conclusion → appendix (verifiable details). Run `tectonic` once on the untouched skeleton first to confirm it compiles.

### Stage 1: top-level recon (yourself, no agents)
- **Clones and temp work dirs go to `./aster-review/.tmp/<name>/` (relative to the working directory), never `~/Downloads`**; after delivery the clones under `.tmp` can be deleted; deliverables land per stage 6.
- Language mix, total line counts (excluding node_modules/target/build/dist/gen/.git).
- Per repository: HEAD (`git rev-parse --short HEAD`), branch, commit count, last commit time, GPG signature ratio (`git log --format='%G?' | sort | uniq -c`).
- Read yourself: README, AGENTS.md, CLAUDE.md, top-level structure — **the project's own contract files are the falsification material**; the prettier the contract, the worse a violation looks.
- author/committer distribution (`git log --format='%an <%ae>' | sort | uniq -c | sort -rn`), feeding a possible attribution analysis later.

### Stage 2: parallel evidence agents per dimension
Count by scale: 20 agents for a four-repo suite, 5–8 for a single repo. Per repo split by "architecture / core mechanisms / focused quality / test discipline", plus cross-repo specials (contract drift, security, overall claim falsification).

Use read-only agents (Explore), with a self-contained brief (the agent cannot see your context):

```
very thorough. You are a code-review recon agent. Repo: <absolute path> (<language / line count / one-line positioning>).
Background: <the project's data flow, two or three sentences>.
Task: an evidence pack for the <dimension> dimension. Read-only, change nothing.
Must check: <5–9 concrete items: entry files, doc claims to compare against, patterns to grep>.
Aster review standards (violations are findings, tagged major/minor/nit): <the relevant subset of the twelve above>.
Output a markdown evidence pack: # <dimension> evidence pack / ## Findings (severity descending; each with location file:line + verbatim quote + judgment and failure scenario) / ## Practices worth praising (with file:line) / ## Architecture facts (for the report: structure, data flow, design decisions, with file:line).
Requirements: quotes must be real and accurate — never invent file:line; separate real defects from style preferences; prefer fewer, better-evidenced findings.
```

Dimension briefs must be concrete (never "look at X"):
- Architecture: module responsibility table, full data-flow chain, dependency direction, README claim spot-checks.
- Quality: grep against the project's own contract, clause by clause (error handling / context propagation / chaining discipline…) + a stats table (call sites, violation counts).
- Tests: real test-function counts vs the README's claimed counts, whether CI runs them, environment-dependent skips, the basis of "N tests pass".
- Security: hardcoded-key grep + git history (`--diff-filter=A`), injection surfaces judged hit by hit, SSRF / path traversal / deserialization, a full key-management table.
- Overall falsification: pick 8–10 README ✅ claims and verify against code, dual-track implementations, fail-fast boundaries, cross-module error-handling uniformity.

### Stage 3: digest the evidence packs
Read and archive each pack as its completion notification arrives. Cross-check: when two packs conflict, adjudicate by reading the code yourself; spot-check 2–3 file:line citations per pack to confirm they're real.

### Stage 4: adjudicate
- Deduplicate and merge findings, cluster by theme (silent degradation / doc drift / dual tracks / security…).
- Re-check severities: downgrade majors with strong mitigation, upgrade the reverse; read the code yourself when unsure.
- Draft the six-dimension verdict table (product direction / code structure / tests / security & protocol / factual accuracy / process guardrails).
- Pick the 3–5 most worth-fixing falsified claims as their own section.
- Distill the "transferable practices" from the positive side.

### Stage 4.5: compare against Aster itself (optional but recommended)
The hardest form of "against the Aster standard" is comparing against Aster's own code. Reference implementations: the AsterForge, AsterDrive, AsterYggdrasil and AsterACME repositories under `github.com/AsterCommunity` (clone locally; verify every citation against a current checkout). Pick comparison points by the mechanisms the reviewed project features:

| Reviewed mechanism | Aster reference | What to compare |
|---|---|---|
| outbox / leases / idempotency | AsterForge auth (`crates/aster_forge_auth/`: sign_in.rs, sessions, tokens) + Drive's send lane | lock order account → flow → mfa → cooldown → token → identity; the `InTransaction` marker; `KeyOrdered` / `ensure_locked` / `insert_locked` (locking a row that doesn't exist yet, not "lock-read then insert"); deterministic-interleaving tests (pause points) + mutation checks ("the mutant is killed only by its own assertion") |
| CI gates | Forge's `scripts/ci/check-*.py` family | check-file-length LIMIT=1000, check-error-types, check-crate-layers, check-test-only-code, public-api-count; crate-test-plan runs the declared test matrix. Compare: what does the reviewed project's CI actually run, what guards are missing |
| Explicit state machines | Forge auth State / Event / `next()` (sign_in.rs) | docs tables generated from `next()`; invariant tests covering every state × event pair |
| Migration discipline | RFC 0001 (db_migration crate) | **Key nuance**: Aster defines "released = in a tag"; on master alone it still counts as unreleased. Unreleased tables may be edited in place; released ones are append-only. If the reviewed project has **no tag/release system at all**, editing an unreleased migration is compliant by Aster's own rules — the defect is "no release boundary makes the executed-but-unreleased grey zone invisible, with no coordination mechanism for collaborators", not the single edit; don't mechanically call it major |
| GPG signatures | every Aster commit `%G?` = G | compare the reviewed project's signature ratio (`git log --format='%G?' \| sort \| uniq -c`) |
| Doc-claim backing | forge-api-consumer-first | "every doc claim has a test / example / tracking issue behind it"; the yardstick for README ✅ falsification |
| API discipline | engineering-standards §3 | one best API, typed errors (never rewrite errors after the fact, never classify by message text), no near-duplicates / dual constructors |

Output shape: fold comparisons into the dimension sections or one standalone "compared with the equivalent Aster mechanism" section. Praise independent convergence on the same solution explicitly (e.g. the reviewed project's outbox trio ≈ Aster's lease + fencing + idempotency key); for gaps, give transferable actions — don't demand the project copy the Aster stack (different language, different ecosystem).

### Stage 5: write the LaTeX
- Follow the skeleton and its custom commands: `\code` (DeclareUrlCommand, ASCII only), `\ui` (short identifiers), the `evidencebox` / `grade` / `keepquote` environments, `lstlisting` blocks.
- **Never put Chinese inside `\code` / `\filepath` / `\ui`** (ctex monospace lacks glyphs → renders as boxes); Chinese goes in body text or quote environments.
- Quoted code comments from the reviewed project keep their original language (Chinese included) inside `lstlisting` or `keepquote`.
- Learning points (学习点) are a signature of the narrative: after every major problem, one portable lesson.
- Tables use booktabs + longtable; verdicts use `\grade{warn|okgreen}{verdict: …}` boxes.
- The appendix holds the reproducible stats (line counts, signature ratios, allow/unwrap counts).

### Stage 6: compile and deliver
- Output to `./aster-review/<project>/<YYYY-MM-DD>/<project>-engineering-review.{tex,pdf}` (relative to the current working directory; `<project>` is the reviewed repo/project's name, `<YYYY-MM-DD>` the review date; `mkdir -p` if needed).
- Compile with `tectonic <file>.tex`; when it errors, check first: Chinese inside `\code`, unescaped `_` / `%` / `&` / `#`, longtable page breaks.
- On delivery report: page count, finding stats (major/minor/nit), the three heaviest findings, what wasn't covered.

### Stage 6.5: deliver the fix list (mandatory)

After the report compiles, produce `<project>-fix-list.md` in the same directory — a check-off list for the requester. Its source is the **final finding list from stage 4** (after dedup and severity re-adjudication), not the raw evidence packs; entries re-adjudicated after the report was finalized follow the final call.

Format requirements:
- Header: project, HEAD, review date, finding stats, one line of usage (fix in order; check off when done).
- Major / Minor / Nit levels; one `- [ ]` checkbox per entry.
- Fixed fields per entry: **location** (file:line, multiple places joined with `/`), **problem** (one sentence), **fix** (a concrete action; for decisions, `needs decision: <option A / option B>`).
- Majors sorted by fix priority, consistent with the conclusion's priority list.
- A final "excluded" section: one line each for re-adjudicated, withdrawn, and judged-not-a-defect entries (entry + reason + date), so later reviews don't re-report them.
- Same red lines as the report: file:line, numbers, verdicts never soften; but the tone may be drier — a checklist is for working, not reading.

## Variant: single-contributor attribution analysis

When the requester asks to evaluate a narrative like "the product's failures were someone else's work", add an independent report:

1. **Identity fingerprints**: `git log --format='%an <%ae>' | sort | uniq -c`, merging same-person aliases by email.
2. **Quantified footprint**: per-repo commit share, +/- line share, directory-level distribution (`--name-only | cut -d/ -f1-2 | uniq -c`) — where their main battlefield is, and who works elsewhere.
3. **Attribution verdicts**: once the main evidence packs are back, run `git log -L` or `git blame` for each major finding to find the introducing author, and build a problem → introducer table.
4. **Fairness**: present both sides — what they genuinely carried (the hardest modules) and what landed on whose watch (heaviest problems in whose main battlefield). Let the data speak; don't take sides.
5. Caveat: **emails may be replaced by the display layer** (a shown email greps to zero raw-byte hits) — count by author name, and keep email details out of documents.

## Pitfalls (don't repeat these)

- **Display-layer word substitution**: the environment renders secret-like words as placeholders (`SECRET_xxx`, garbled variable names). When a file or directory name shows a strange placeholder, suspect rendering, not repo corruption; verify at the byte level (grep raw content); never "helpfully fix" such words. Recon agents can be misled too — remind briefs that "a garbled variable in your output may be a rendering artifact".
- **Substitution is bidirectional**: Python's four-letter no-op statement keyword (code points 112/97/115/115) gets rendered as the placeholder s-e-w-l — tool **output** is substituted, and so are the keywords you yourself write into command arguments and file contents before they arrive (two greps comparing the argument will show the same word; even a note written into SKILL.md gets polluted). The reliable test is in-process **boolean/counting** checks (build a candidate string by code-point concatenation, output True/False or a number — content strings like repr/od hex sequences are polluted by the display layer just the same; a real-world tar argument once "self-certified" its own wrong bytes this way). A parseable AST doesn't disprove the artifact (NameError is a runtime error); you need runtime/semantic evidence. When summarizing, read the placeholder words in evidence packs back as the original words, and never write "except: <placeholder> raises NameError" as a real defect. When a document must mention such a word, use code points or a broken-up spelling ("the four-letter keyword"), never the contiguous literal.
- **Parsing git shortstat with awk**: mixing `--format` with `--shortstat` parses badly; use `git log --author=X --shortstat --format=""` and grep insertion/deletion directly.
- **`--author` matches by name**, which is more stable than matching by email (see above).
- **Sub-agent line numbers**: the agent may have read a different revision; spot-check the key file:line citations when summarizing.
- **tectonic compiles**: Chinese is fine in longtable cells, not in `\code`; check `%` comments and `\&` escapes.
- **Twenty agents' notifications arrive in batches**: after each pack, one short progress note is enough; wait until all have arrived before stage 4 — never write conclusions from half the evidence.

## Before delivery: prose polish (mandatory)

After the body is written and compiles, **run the following two skills in order — not skippable, and "no time / small change" is not an excuse**; only an explicit waiver from the requester lifts this. They are user-installed Claude skills (`~/.claude/skills/no-ai-slop`, `~/.claude/skills/humanizer-zh`), not shipped with this repository; where they are not installed, apply the checks below by hand:

1. **`/no-ai-slop`** (detection mode): sweep the `.tex` body for AI tells — stacked "not X but Y" constructions, forced triads, dash overuse, hollow summaries ("this isn't just… it's…"), marketing adjectives (扎实/卓越/教科书级 — unless quoting the reviewed report). Rewrite or delete; facts and file:line stay untouched.
2. **`/humanizer-zh`**: polish the Chinese section by section — remove template phrasing, repeated wording and AI cadence; keep the reviewer's critical edge, the verdict boxes' hard lines, and the "learning point" teaching voice — those three are style assets, don't sand them off.
3. After both, recompile with `tectonic` and confirm the page count and structure survived the edits.
4. Note in the delivery that both skills ran (or were explicitly waived).

Red line: polish touches narrative prose only; quoted code, README excerpts, commit messages and file:line citations are forensics, not prose — untouched. Numbers and verdicts never soften for the sake of flow.
