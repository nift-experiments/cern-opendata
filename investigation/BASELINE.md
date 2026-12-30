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

0 issues across all 31,671 routes; exhaustive checks of 31,494 records (title, DOI, licence, type, experiment, collection, file count, every file URI/checksum = 467,233), 81 docs (titles, 349 headings, 306 code blocks), 93 facet pages, search membership, sitemap; negative controls 14/14 on disposable fixture.

## Benchmark evidence (local workstation; not Linode-certified)

Local workstation: cold full 35.6 s (prepare 26.8 s + Nift build 8.8 s, 31,671 pages). After dependency-aware caching: settled no-change 0.78-0.88 s (0 pages), single doc edit 1.22 s (1 page), shared filter template edit 0.94 s (93 pages), down from ~13.0-13.2 s before optimisation; cold prepare still full metadata validation (31.5k records). Public ~835 MB, generated ~502 MB, search index 12.9 MB.
