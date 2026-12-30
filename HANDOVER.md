# HANDOVER — CERN Open Data Portal — metadata catalogue (faithful)

## Status: verified migration complete for declared scope

- Pinned upstream: https://github.com/cernopendata/opendata.cern.ch @ `ffe2c2cb7c608aab92e1f24213e67efbff5f7f07`.
- Nift: certified v4.24.0, binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`, no core modifications.
- Verification: Round 2 extended verifier: 0 issues over 31,671 routes, 31,494 records, 467,233 file references, 22,695 DOIs, 25,382 licences, 81 docs (349 headings, 306 code blocks), 93 facets, search/sitemap plus relation/file-size/publisher probes; negative controls 16/16. Batch maintenance: 1 change byte-exact; batches 10-10,000 differ on 2-3/31,671 routes due index ordering/licence facet updates and reverse reference dependencies, documented as limitation.
- Performance (Linode Round 2 raw samples; no 95% CI): Round 2 Linode g6-dedicated-4 (raw samples, no 95% CI): cold 84.82-85.33 s (prepare 62.3 s + Nift build 22.5-23.1 s); settled no-change 0.748-0.897 s (0 rebuilt); doc edit 1.33-1.37 s (1 page); filter template 0.93-0.96 s (93 pages); prepared-input full Nift build 21.94 s at 133 MB RSS. Before optimization on same Linode no-change 1.552-1.758 s. Public 834.95 MB; generated 502.4 MB; search 13.02 MB (gzip 1.01 MB). Batch 1 incremental 1.60 s vs clean 83.72 s exact; batch 10,000 55.43 s vs 80.05 s with 3 differing routes. Round-2 stretch targets missed; skeleton expansion (43,602 title-only entries) excluded for lack of full metadata.
- Evidence files: `verification/` (committed reports) and campaign `evidence/provenance.json`, `evidence/benchmarks_*.json`, `evidence/incremental_tests.json`.

## Entry points

- Preparation/publication scripts are under `scripts/` (see README reproduce commands).
- `mode.json` distinguishes faithful vs agent-optimised repository.
- `source/upstream.json` records pinned revision and scope.

## Current limitations / handover notes

- Round 2 timings are raw samples on one temporary Linode g6-dedicated-4 (no 95% confidence certification); Round 1 local measurements are retained in campaign evidence. The Linode was deleted and cleanup verified; see campaign PROGRESS/HANDOVER for exact cost. A future round can add ABBA repetitions and confidence intervals.
- Generated output and upstream source can be recreated from the pinned revision; large outputs are gitignored.
- See `investigation/KNOWN-DIVERGENCES.md` for explicit scope boundaries and divergences.
- Do not modify Nift core; report any core issue with a minimal reproduction separately.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.
