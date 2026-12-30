# HANDOVER — CERN Open Data Portal — metadata catalogue (faithful)

## Status: verified migration complete for declared scope

- Pinned upstream: https://github.com/cernopendata/opendata.cern.ch @ `ffe2c2cb7c608aab92e1f24213e67efbff5f7f07`.
- Nift: certified v4.24.0, binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`, no core modifications.
- Verification: 0 issues across all 31,671 routes; exhaustive checks of 31,494 records (title, DOI, licence, type, experiment, collection, file count, every file URI/checksum = 467,233), 81 docs (titles, 349 headings, 306 code blocks), 93 facet pages, search membership, sitemap; negative controls 14/14 on disposable fixture.
- Performance (local host, NOT Linode-certified): Local workstation: cold full 35.6 s (prepare 26.8 s + Nift build 8.8 s, 31,671 pages). After dependency-aware caching: settled no-change 0.78-0.88 s (0 pages), single doc edit 1.22 s (1 page), shared filter template edit 0.94 s (93 pages), down from ~13.0-13.2 s before optimisation; cold prepare still full metadata validation (31.5k records). Public ~835 MB, generated ~502 MB, search index 12.9 MB.
- Evidence files: `verification/` (committed reports) and campaign `evidence/provenance.json`, `evidence/benchmarks_*.json`, `evidence/incremental_tests.json`.

## Entry points

- Preparation/publication scripts are under `scripts/` (see README reproduce commands).
- `mode.json` distinguishes faithful vs agent-optimised repository.
- `source/upstream.json` records pinned revision and scope.

## Current limitations / handover notes

- All published timings in this campaign are local exploratory measurements. No Linode instance was provisioned; estimated Linode expenditure for this campaign is US$0.00. A future round should repeat the benchmark matrix on a Linode per campaign protocol.
- Generated output and upstream source can be recreated from the pinned revision; large outputs are gitignored.
- See `investigation/KNOWN-DIVERGENCES.md` for explicit scope boundaries and divergences.
- Do not modify Nift core; report any core issue with a minimal reproduction separately.
