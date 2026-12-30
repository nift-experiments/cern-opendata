# Baseline — CERN Open Data Portal — metadata catalogue (faithful)

- Upstream repository: https://github.com/cernopendata/opendata.cern.ch
- Pinned commit: `ffe2c2cb7c608aab92e1f24213e67efbff5f7f07`
- Upstream technology: Invenio/Python portal + JSON records/docs
- Licence/rights: Repository code/data source GPL-2.0; per-record scientific dataset licences preserved (CC0-1.0, GPL-3.0-only, MIT, Apache-2.0 etc). Scientific data payloads are not downloaded or mirrored; authoritative files remain on CERN storage.
- Source model: Pinned data/records JSON (31,494 records) + data/docs authored Markdown/metadata (81 pages) -> deterministic record contexts, 93 facet pages, search, sitemap. Excludes skeleton-generated live-portal records and all scientific file payloads.
- Corpus counts: 31,494 record pages + 81 doc pages + 93 facet pages + home/records/docs indexes = 31,671 routes; 467,233 file references, 22,695 DOIs, 25,382 licences.
- Nift version: v4.24.0 (certified release; binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`)

## Reproduction boundary

Generation/verification commands are listed in the repository README. Upstream source is acquired at the pinned commit and never modified. Outputs, generated contexts and local toolchains are gitignored. Where upstream generators are retained (Doxygen XML for C++, MkDocs baseline for CMS comparison), their role and measured cost are documented in the campaign report.

## Verification evidence

Round 2 extended verifier: 0 issues over 31,671 routes, 31,494 records, 467,233 file references, 22,695 DOIs, 25,382 licences, 81 docs (349 headings, 306 code blocks), 93 facets, search/sitemap plus relation/file-size/publisher probes; negative controls 16/16. Batch maintenance: 1 change byte-exact; batches 10-10,000 differ on 2-3/31,671 routes due index ordering/licence facet updates and reverse reference dependencies, documented as limitation.

## Benchmark evidence (temporary Linode Round 2 raw samples; R1 local in archive)

Round 2 Linode g6-dedicated-4 (raw samples, no 95% CI): cold 84.82-85.33 s (prepare 62.3 s + Nift build 22.5-23.1 s); settled no-change 0.748-0.897 s (0 rebuilt); doc edit 1.33-1.37 s (1 page); filter template 0.93-0.96 s (93 pages); prepared-input full Nift build 21.94 s at 133 MB RSS. Before optimization on same Linode no-change 1.552-1.758 s. Public 834.95 MB; generated 502.4 MB; search 13.02 MB (gzip 1.01 MB). Batch 1 incremental 1.60 s vs clean 83.72 s exact; batch 10,000 55.43 s vs 80.05 s with 3 differing routes. Round-2 stretch targets missed; skeleton expansion (43,602 title-only entries) excluded for lack of full metadata.
