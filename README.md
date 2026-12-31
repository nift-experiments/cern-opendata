# CERN Open Data Portal — metadata catalogue — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · primary Nift v4.25.0; v4.24.0 compatibility retained**  
_Nift binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`; no Nift core changes._  
Not affiliated with, authorised by, sponsored by or endorsed by CERN or the upstream project.

## Pinned inputs and licences

- Upstream: https://github.com/cernopendata/opendata.cern.ch @ `ffe2c2cb7c608aab92e1f24213e67efbff5f7f07`
- Stack: Invenio/Python portal + JSON records/docs
- Rights: Repository code/data source GPL-2.0; per-record scientific dataset licences preserved (CC0-1.0, GPL-3.0-only, MIT, Apache-2.0 etc). Scientific data payloads are not downloaded or mirrored; authoritative files remain on CERN storage.
- See `ATTRIBUTION.md`, `source/upstream.json`, `investigation/BASELINE.md` and `LICENSE`.

## Architecture

Pinned data/records JSON (31,494 records) + data/docs authored Markdown/metadata (81 pages) -> deterministic record contexts, 93 facet pages, search, sitemap. Excludes skeleton-generated live-portal records and all scientific file payloads.

- Routes/corpus: 31,494 record pages + 81 doc pages + 93 facet pages + home/records/docs indexes = 31,671 routes; 467,233 file references, 22,695 DOIs, 25,382 licences.
- Verification: Round 2 extended verifier: 0 issues over 31,671 routes, 31,494 records, 467,233 file references, 22,695 DOIs, 25,382 licences, 81 docs (349 headings, 306 code blocks), 93 facets, search/sitemap plus relation/file-size/publisher probes; negative controls 16/16. Batch maintenance: 1 change byte-exact; batches 10-10,000 differ on 2-3/31,671 routes due index ordering/licence facet updates and reverse reference dependencies, documented as limitation.
- Performance (faithful, Round 2 Linode raw samples; no 95% CI; local Round 1 archive in campaign evidence): Round 2 Linode g6-dedicated-4 (raw samples, no 95% CI): cold 84.82-85.33 s (prepare 62.3 s + Nift build 22.5-23.1 s); settled no-change 0.748-0.897 s (0 rebuilt); doc edit 1.33-1.37 s (1 page); filter template 0.93-0.96 s (93 pages); prepared-input full Nift build 21.94 s at 133 MB RSS. Before optimization on same Linode no-change 1.552-1.758 s. Public 834.95 MB; generated 502.4 MB; search 13.02 MB (gzip 1.01 MB). Batch 1 incremental 1.60 s vs clean 83.72 s exact; batch 10,000 55.43 s vs 80.05 s with 3 differing routes. Round-2 stretch targets missed; skeleton expansion (43,602 title-only entries) excluded for lack of full metadata.

## Reproduce

```sh
pip install -r requirements.txt   # Python-Markdown/pymdownx/PyYAML/bs4/lxml as needed
# acquisition: fetch pinned cernopendata/opendata.cern.ch data/records + data/docs and extract compact records as in source/upstream.json
python3 scripts/prepare.py --records <opendata-compact.json.gz> --docs-dir <pinned/docs> --stage all --force --all
python3 scripts/verify.py --site public --records <compact.gz> --docs-dir <pinned/docs>
python3 scripts/negative_controls.py --records <compact.gz> --docs-dir <pinned/docs>
```

Generated contexts and output trees are gitignored. Upstream source is fetched at the pinned revision; see `investigation/BASELINE.md`.

## Known limitations

- Round 2 benchmarks were measured on a temporary Linode g6-dedicated-4 as raw samples without 95% CI; Round 1 local measurements are archived. See campaign `evidence/round2/` and `HANDOVER.md`. Expanded ROOT Reference has one known TOC anchor; Open Data batch maintenance differs on 2-3 of 31,671 routes for batches >=10. No generated output is committed.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.


## Round 5

See [ROUND5.md](ROUND5.md) for Round 5 performance, exact 1–25,000 operation certification, task runner and browser results.

## Round 5.1

See [ROUND5.1.md](ROUND5.1.md) for the Round 5.1 performance, task-graph and verification changes.

## Round 6

See [ROUND6.md](ROUND6.md) for the Round 6 optimisation, adaptive maintenance and certification work.
