---
type: index
up: "[[WIKI-INDEX]]"
created: "2026-08-17"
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
| EDMD1 | X-linked | EMD | MONDO:0100531 |
| EDMD2 | Autosomal dominant | LMNA | MONDO:0021569 |
| EDMD3 | Autosomal recessive | LMNA | MONDO:0014676 |
| EDMD4 | Autosomal dominant | SYNE1 | MONDO:0013071 |
| EDMD5 | Autosomal dominant | SYNE2 | MONDO:0013072 |
| EDMD6 | X-linked | FHL1 | MONDO:0800318 |
| EDMD7 | Autosomal dominant | TMEM43 | MONDO:0013677 |

**Note on EDMD6:** unlike the other six subtypes, MONDO:0800318 currently carries **no OMIM cross-reference** in Monarch's knowledge graph (only GARD/MEDGEN/UMLS xrefs). OMIM has no phenotype entry titled "Emery-Dreifuss muscular dystrophy 6" — the closest OMIM phenotype for FHL1-related disease is OMIM:300696 ("X-linked myopathy with postural muscle atrophy," XMPMA), but that maps to a different MONDO term (MONDO:0010401), not MONDO:0800318. Treat EDMD6 as MONDO-only until OMIM/Monarch reconcile this.

## Categories

<!-- As top-level categories emerge in index_EDMD.md, mirror their
     headers here with 1-3 representative links per category. This is a
     curated human-facing nav surface, not a comprehensive catalog —
     leave that to the Index. -->

*No categories yet. Add them here as the wiki grows.*

## Getting Started

Ask your LLM to ingest key project documents:

> "Read the README and any key docs, then build out the wiki with concept pages, entity pages, and cross-references."

See [SCHEMA](SCHEMA_EDMD) for wiki conventions and maintenance workflows.
