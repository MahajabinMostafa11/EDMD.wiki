---
type: source-summary
up: "[[Home_EDMD]]"
created: "2026-08-17"
timestamp: "2026-08-17T02:55:06-04:00"
---

# Publications EDMD Corpus

Raw source `raw sources/publications_edmd.json` (36 MB) — a bibliography of 1002 publications tagged `Emery-Dreifuss Muscular Dystrophy`, aggregated from PubMed, Web of Science, and Google Scholar.

## Shape

- 1002 records, each with `title`, `authors`, `publication_year`, `journal_source`, `abstract`, `doi`, `pubmed_id`, `keywords`, `diseases`, `sources`, and a `claude_enrichment` block (peer-review/venue inference, not used for the subtype counts below).
- Publication years span 1974–2026 (1001 of 1002 records have a year).
- Source overlap: PubMed 905, Web of Science 782, Google Scholar 356 (records may carry more than one source tag).
- All 1002 records carry a single `diseases` tag, `{"code": "EDMD", "name": "Emery-Dreifuss Muscular Dystrophy"}` — the corpus is **not** subtype-tagged at the source level. No record is `corpus_excluded` or `needs_review`.

## Subtype coverage (derived, not source-tagged)

Because the corpus has no subtype field, per-subtype counts below are keyword matches against `title + abstract`, case-insensitive regex, one search per gene:

| Subtype | Gene | Regex | Matches (of 1002) |
|---|---|---|---|
| EDMD1 | EMD | `\bemerin\b\|\bEMD\b` | 349 |
| EDMD2 + EDMD3 (undifferentiated) | LMNA | `\blamin\s*a/?c\b\|\bLMNA\b\|\blaminopath` | 421 |
| EDMD4 | SYNE1 | `\bSYNE1\b\|\bnesprin-?1\b` | 39 |
| EDMD5 | SYNE2 | `\bSYNE2\b\|\bnesprin-?2\b` | 30 |
| EDMD6 | FHL1 | `\bFHL1\b` | 43 |
| EDMD7 | TMEM43 | `\bTMEM43\b` | 9 |

**LMNA does not separate EDMD2 (autosomal dominant) from EDMD3 (autosomal recessive)** — both are caused by the same gene, and inheritance pattern is not reliably keyword-detectable from title/abstract alone. Of the 421 LMNA matches, 41 additionally match `\bautosomal.?recessive\b|\brecessive\b`; this is a rough proxy for EDMD3-relevant coverage, not a validated split, and is reported as such on the EDMD2/EDMD3 pages.

Row counts are not mutually exclusive (a paper can mention more than one gene) and do not sum to 1002.

## Subtype pages built from this corpus

- [EDMD1 (EMD)](EDMD1-EMD)
- [EDMD2 (LMNA, autosomal dominant)](EDMD2-LMNA-Autosomal-Dominant)
- [EDMD3 (LMNA, autosomal recessive)](EDMD3-LMNA-Autosomal-Recessive)
- [EDMD4 (SYNE1)](EDMD4-SYNE1)
- [EDMD5 (SYNE2)](EDMD5-SYNE2)
- [EDMD6 (FHL1)](EDMD6-FHL1)
- [EDMD7 (TMEM43)](EDMD7-TMEM43)

The [LINC Complex](LINC-Complex) concept page consolidates a mechanism that recurs across the EDMD1, EDMD4, and EDMD5 pages above: several corpus titles matching those three genes co-mention each other's proteins directly (e.g. lamin A anchoring emerin; Nesprin-1/Nesprin-2 sharing a dynein-adapter pathway).

See also: [Home](Home_EDMD)
