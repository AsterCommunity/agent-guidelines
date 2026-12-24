# review-packets (local, not in git)

Per-crate review packets for AsterForge's crate-by-crate beta.2 review. They are product-specific, so they stay out of git — clone this repo and this directory will be empty until an agent round regenerates the packets.

## Layout

One file pair per Forge crate:

- `<crate>.md` — the review snapshot for one crate.
- `<crate>.items.md` — the raw call-site list backing every count in the snapshot.

Packets are read-only snapshots pinned to a Forge `origin/master` SHA and a date, stated in the first line of each snapshot.

## Snapshot structure

Each `<crate>.md` has five fixed sections:

1. **Public surface** — public item counts (via `scripts/ci/public-api-count.py` with the product features) and where those items are called: product call sites, Forge-internal-only, or unused. Counts are `git grep -w` leads, not proof; the full list lives in `.items.md`.
2. **Size and churn** — implementation vs. test lines, largest files, recent commit/churn concentration.
3. **Most-patched mechanisms** — which PRs touched the crate's design vs. only its surface.
4. **Possible over-design** — candidates only, explicitly not decisions.
5. **Protocol and security details still left to products** — what a consumer must implement itself.

The counts feed the thin-surface and scope reviews; nothing here is merged automatically.
