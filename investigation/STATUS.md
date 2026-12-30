# Migration status — CERN Open Data Portal — metadata catalogue

**Status:** complete for declared campaign scope; verified, with Round 2 temporary-Linode benchmark samples and documented limitations.

- Faithful/agent mode: faithful
- Corpus: 31,494 record pages + 81 doc pages + 93 facet pages + home/records/docs indexes = 31,671 routes; 467,233 file references, 22,695 DOIs, 25,382 licences.
- Verification: Round 2 extended verifier: 0 issues over 31,671 routes, 31,494 records, 467,233 file references, 22,695 DOIs, 25,382 licences, 81 docs (349 headings, 306 code blocks), 93 facets, search/sitemap plus relation/file-size/publisher probes; negative controls 16/16. Batch maintenance: 1 change byte-exact; batches 10-10,000 differ on 2-3/31,671 routes due index ordering/licence facet updates and reverse reference dependencies, documented as limitation.
- Limitations: Linode samples are raw (no 95% CI); expanded ROOT Reference has one known TOC anchor issue; Open Data batch maintenance has 2-3/31,671 route divergences; upstream rights/scope caveats in `KNOWN-DIVERGENCES.md`; no generated `public/` artifacts committed.
