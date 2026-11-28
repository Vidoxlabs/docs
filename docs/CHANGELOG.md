# Changelog

Earlier hub history lives in git history and [docs/sync.md](sync.md).

## Unreleased

### Added

- Register `CAP-20`, the user-created agent definition led by `seed`, in the capability catalog and ledger (`M3`, horizon `next`); the row mirrors `seed`'s own ledger, which holds the capability `in-progress` and `specified` with its first slice landed and its `bloom` consumption slice still open (CAP-01, docs#13).
- Register `CAP-21`, the autonomy policy record led by `seed`, and `CAP-22`, first-run setup in the terminal led by `bloom`, in the capability catalog and ledger (`M3`, horizon `now`/`next`); both are `implemented` in their owning repositories with their tests on record (CAP-01, docs#12).
- Sync `vivarium`'s `README.md`, `AGENTS.md`, and `docs/` as a source, so the umbrella's product brief and decision records reach readers with every other member's pages (docs#4).
- Phase 0 hub development timeline scaffold (`docs/timeline/`), proposal and ADR templates (`docs/proposals/`, `docs/adr/`), changelog convention (`docs/conventions/changelog.md`), family glossary (`docs/glossary.md`), and hub capability ledger (`docs/capabilities/`) for `CAP-01` and `CAP-02` (CAP-01, docs#1).
- Owner questions workflow and pull request decision records (CAP-01, docs#2).
