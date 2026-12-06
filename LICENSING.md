# Licensing Overview — finkeissen

Copyright (C) 2024–2026 Ekkehard Finkeissen. This page is the central licence
map for all repositories under https://github.com/finkeissen. The `NOTICE`
files in the individual repositories refer here. Where a repository's `LICENSE`
header contains more specific scope statements, those prevail for that
repository.

## Tiers

| Tier | Scope | Licence | Where |
|---|---|---|---|
| **1 — Software** | source code of tools and engines | **AGPL-3.0** | `mms` (whole repository); `matrix` → folder `2_engine/`; `life` → folder `workbench/scripts/` |
| **2 — Epistemic artefacts** | text, schemas, knowledge instances, hypotheses, predictions | **CC BY-SA 4.0** | `research-program` (except `books/`), `matrix` (root), `hypotheses`, `predictions`, `invest`, `life` |
| **3 — Books** | PDFs, titles and book material in `research-program/books/` | **not licensed — all rights reserved**; published teasers for personal reading only (no redistribution, modification or commercial use) | `research-program` → `books/` |
| **4 — Third-party material** | imported external data (e.g. WHO ICD-11 domain data in `matrix`) | original terms of the rights holder; these repositories grant no further rights | `matrix` |
| **0 — Legacy archive** | inadmissible artefacts | **all rights reserved**; kept publicly readable for transparency and audit only — readability is not a licence grant | `legacy` |

## Exception: `accountability`

`accountability` is not in tier 2. Its `general/` folder is licensed **CC BY-NC-SA 4.0**; its `program/` and `results/` folders are **all rights reserved** (publicly readable for transparency only). The repository's own `LICENSE` and `NOTICE` are operative.

## Attribution (tier 2)

When reusing CC BY-SA 4.0 material, credit:
“Ekkehard Finkeissen — Finkeissen Research Program (https://github.com/finkeissen)”
and indicate changes. Derivatives must be shared under the same licence.

## Policy

- Local experimental runs and unreleased evidence remain private until
  deliberately published under the licence of the target repository.
- Full book volumes remain with the author (print/PDF); repositories carry
  teasers only, except works never published as books (bootloader, dentistry),
  which appear complete there but remain all rights reserved.
- Statements on licences in text or manifests never override this map;
  the repository-level LICENSE files are the operative documents.
