---
type: index
up: "[[WIKI-INDEX]]"
created: "2026-08-17"
timestamp: "2026-08-17T02:48:48-04:00"
mondo:
  - "MONDO:0100531"   # EDMD1, X-linked (EMD)
  - "MONDO:0021569"   # EDMD2, autosomal dominant (LMNA)
  - "MONDO:0014676"   # EDMD3, autosomal recessive (LMNA)
  - "MONDO:0013071"   # EDMD4, autosomal dominant (SYNE1)
  - "MONDO:0013072"   # EDMD5, autosomal dominant (SYNE2)
  - "MONDO:0800318"   # EDMD6, X-linked (FHL1) — no OMIM xref in Monarch yet
  - "MONDO:0013677"   # EDMD7, autosomal dominant (TMEM43)
---

# EDMD

Welcome to the project wiki. This is an LLM-maintained knowledge base that grows as the project evolves.

## Navigation

- **[Index](index_EDMD)** — Full catalog of all wiki pages
- **[Log](log_EDMD)** — Chronological record of wiki updates

## Disease Subtypes

EDMD is genetically heterogeneous — seven distinct MONDO-cataloged subtypes, each with its own causal gene and inheritance pattern. `mondo:` on this page is a **list**, one entry per subtype (see [SCHEMA](SCHEMA_EDMD) for the list-vs-single-id convention). Confirmed against the live Monarch API (`api-v3.monarchinitiative.org`) on 2026-08-17:

| Subtype | Inheritance | Gene | MONDO |
|---|---|---|---|
| [EDMD1](EDMD1-EMD) | X-linked | EMD | MONDO:0100531 |
| [EDMD2](EDMD2-LMNA-Autosomal-Dominant) | Autosomal dominant | LMNA | MONDO:0021569 |
| [EDMD3](EDMD3-LMNA-Autosomal-Recessive) | Autosomal recessive | LMNA | MONDO:0014676 |
| [EDMD4](EDMD4-SYNE1) | Autosomal dominant | SYNE1 | MONDO:0013071 |
| [EDMD5](EDMD5-SYNE2) | Autosomal dominant | SYNE2 | MONDO:0013072 |
| [EDMD6](EDMD6-FHL1) | X-linked | FHL1 | MONDO:0800318 |
| [EDMD7](EDMD7-TMEM43) | Autosomal dominant | TMEM43 | MONDO:0013677 |

**Note on EDMD6:** unlike the other six subtypes, MONDO:0800318 currently carries **no OMIM cross-reference** in Monarch's knowledge graph (only GARD/MEDGEN/UMLS xrefs). OMIM has no phenotype entry titled "Emery-Dreifuss muscular dystrophy 6" — the closest OMIM phenotype for FHL1-related disease is OMIM:300696 ("X-linked myopathy with postural muscle atrophy," XMPMA), but that maps to a different MONDO term (MONDO:0010401), not MONDO:0800318. Treat EDMD6 as MONDO-only until OMIM/Monarch reconcile this.

## Categories

### Disease Subtypes

- [EDMD1 (EMD)](EDMD1-EMD)
- [EDMD3 (LMNA, autosomal recessive)](EDMD3-LMNA-Autosomal-Recessive) — MONDO id correction landed here
- [EDMD6 (FHL1)](EDMD6-FHL1) — the one subtype with no OMIM xref

### Sources

- [Publications-EDMD-Corpus](Publications-EDMD-Corpus) — 1002-record bibliography backing the subtype pages

## Getting Started

Ask your LLM to ingest key project documents:

> "Read the README and any key docs, then build out the wiki with concept pages, entity pages, and cross-references."

See [SCHEMA](SCHEMA_EDMD) for wiki conventions and maintenance workflows.
