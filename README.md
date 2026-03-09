# NEKpress — Bartleby, the Scrivener Analysis (Public)

Public, MIT-licensed **quantitative / text-only analysis** supporting a private KDP paperback edition of
Herman Melville’s *Bartleby, the Scrivener: A Story of Wall-Street*.

This repository intentionally focuses on:

- pinning the public-domain canonical story text from a deterministic private ingest release, and
- generating reproducible analysis artifacts (CSV + SHA receipts).

Editorial apparatus (essays, notes, reader’s guide) is private and lives in the paperback repo.

## Run locally

```bash
ruff check .
pytest -q
python -m nekpress_apparatus.run --work bartleby_scrivener
```
