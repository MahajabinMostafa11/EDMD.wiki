---
type: entity
up: "[[Home_EDMD]]"
created: "2026-08-17"
timestamp: "2026-08-17T02:55:06-04:00"
mondo: "MONDO:0014676"
source: "[[Publications-EDMD-Corpus]]"
---

# EDMD3 — Autosomal Recessive Emery-Dreifuss Muscular Dystrophy (LMNA)

The autosomal recessive form of Emery-Dreifuss muscular dystrophy, caused by variants in `LMNA` (lamin A/C) — the same gene as [EDMD2 (LMNA, autosomal dominant)](EDMD2-LMNA-Autosomal-Dominant), inherited recessively rather than dominantly.

## Genetics

- Gene: `LMNA` (lamin A/C)
- Inheritance: Autosomal recessive
- MONDO: MONDO:0014676 — corrected during MONDO id verification. The id previously on file, MONDO:0008406 ("obsolete autosomal recessive Emery-Dreifuss muscular dystrophy"), is flagged `deprecated: true` by the live Monarch API; MONDO:0014676 is its current, non-deprecated replacement.
- OMIM: 616516

## Corpus coverage

`LMNA` is shared with EDMD2 and not separable from it by keyword search — see [Publications-EDMD-Corpus](Publications-EDMD-Corpus) for the full method. Of the 421 records matching `\blamin\s*a/?c\b|\bLMNA\b|\blaminopath`, 41 additionally match `\bautosomal.?recessive\b|\brecessive\b` (case-insensitive) — a rough proxy for EDMD3-relevant coverage, not a validated subtype-specific count. Representative title from that subset:

- "Autosomal-Recessive LMNA Dilated Cardiomyopathy"

## Notes

The MONDO correction on this page (0008406 → 0014676) is the reason this ingest exists: the prior id resolved to a term the live API marks obsolete, with no automatic redirect. Treat any other MONDO id encountered in older notes as unverified until re-checked against `api-v3.monarchinitiative.org`. It is the first of two id corrections made during this ingest — the other is the OMIM correction on [EDMD5 (SYNE2)](EDMD5-SYNE2).

See also: [Home](Home_EDMD), [Publications-EDMD-Corpus](Publications-EDMD-Corpus), [EDMD2 (LMNA, autosomal dominant)](EDMD2-LMNA-Autosomal-Dominant), [EDMD5 (SYNE2)](EDMD5-SYNE2)
