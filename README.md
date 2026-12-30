# CERN Open Data Portal — metadata catalogue — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · certified Nift v4.24.0**  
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
- Verification: 0 issues across all 31,671 routes; exhaustive checks of 31,494 records (title, DOI, licence, type, experiment, collection, file count, every file URI/checksum = 467,233), 81 docs (titles, 349 headings, 306 code blocks), 93 facet pages, search membership, sitemap; negative controls 14/14 on disposable fixture.
- Performance (faithful, local workstation, **not Linode-certified**): Local workstation: cold full 35.6 s (prepare 26.8 s + Nift build 8.8 s, 31,671 pages). After dependency-aware caching: settled no-change 0.78-0.88 s (0 pages), single doc edit 1.22 s (1 page), shared filter template edit 0.94 s (93 pages), down from ~13.0-13.2 s before optimisation; cold prepare still full metadata validation (31.5k records). Public ~835 MB, generated ~502 MB, search index 12.9 MB.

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

- Benchmarks were measured on a local Linux workstation, not a dedicated Linode; they are exploratory comparisons, not statistically certified Linode publication results. See campaign `evidence/provenance.json` and `HANDOVER.md`.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.
