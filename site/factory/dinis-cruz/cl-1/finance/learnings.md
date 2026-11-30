# Learnings

- 2026-11-29 23:31 UTC: Higgsfield's ledger.json in the Studio repo shows per-request credits that sum to 406.47, but its check note splits that differently (36.5 + 369.97) from the per-request sums (46.5 + 359.97). Same total, split disagrees: queried, not resolved.
  Resolved 30 Nov: both splits are right (by batch vs by request); see the ledger reconciliation.
- 2026-11-29 23:31 UTC: Site__Platform__Higgsfield data/spend.json is not at that path on raw GitHub; status.md names site/data/spend.json. Not readable from here without add_repo.
