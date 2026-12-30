# Migration status — CERN Open Data Portal — metadata catalogue

**Status:** complete for declared campaign scope; verified and benchmarked locally.

- Faithful/agent mode: faithful
- Corpus: 31,494 record pages + 81 doc pages + 93 facet pages + home/records/docs indexes = 31,671 routes; 467,233 file references, 22,695 DOIs, 25,382 licences.
- Verification: 0 issues across all 31,671 routes; exhaustive checks of 31,494 records (title, DOI, licence, type, experiment, collection, file count, every file URI/checksum = 467,233), 81 docs (titles, 349 headings, 306 code blocks), 93 facet pages, search membership, sitemap; negative controls 14/14 on disposable fixture.
- Limitations: local (non-Linode) timings; upstream rights/scope caveats in `KNOWN-DIVERGENCES.md`; no generated `public/` artifacts committed.
