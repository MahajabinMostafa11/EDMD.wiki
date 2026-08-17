---
type: index
up: "[[Home_EDMD]]"
timestamp: "2026-08-17T13:46:36Z"
---

# Log — EDMD

Chronological record of wiki activity.

## [2026-08-17] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-17] update | MONDO ontology support + subtype id corrections
- by: Mahajabin Mostafa via claude-code
- Verified all seven EDMD subtype OMIM→MONDO mappings against the live Monarch API (api-v3.monarchinitiative.org); corrected EDMD3 (MONDO:0008406, deprecated → MONDO:0014676) and EDMD5 (OMIM:614707, which resolves to an unrelated disease → corrected to OMIM:612999 → MONDO:0013072)
- Added mondo: as a YAML list to Home_EDMD.md frontmatter (one entry per subtype) plus created: date; documented the list-on-Home vs single-id-on-subtype-page convention, the modified: field, and created: as a required field in SCHEMA_EDMD.md
- Added scripts/kg/local-context.jsonld (main repo) so build-graph.py resolves MONDO/mondo/modified curies to real IRIs; threaded a --mondo flag through wiki/init-wiki.sh and scripts/adopt.sh for future wikis

## [2026-08-17] ingest | EDMD disease subtype pages from publications corpus
- by: Mahajabin Mostafa via claude-code
- Read raw sources/publications_edmd.json (1002 records, PubMed/Web of Science/Google Scholar, 1974-2026); filed Publications-EDMD-Corpus.md (source-summary) documenting its shape and a reproducible keyword-match method for per-subtype coverage
- Created seven subtype entity pages (EDMD1-EMD through EDMD7-TMEM43), each with a single mondo: id, OMIM status, corpus match count + representative titles, and cross-references
- Flagged EDMD6 (MONDO:0800318) as having no OMIM xref in Monarch's KG, and flagged SUN1/SUN2/TTN (mentioned in one EDMD7-matching paper as additional EDMD-associated genes) as a lint follow-up — no MONDO subtype page exists for them yet
- Updated index_EDMD.md (Disease Subtypes + Sources categories) and Home_EDMD.md (Categories section, subtype table now links to pages)

## [2026-08-17] lint | Reciprocity, index gap, LINC complex
- by: Mahajabin Mostafa via claude-code
- Ran the full lint checklist (orphans, dead links, stale claims, frontmatter, untyped pages, missing concepts, reciprocity via scripts/wiki-reciprocity.py, index gaps, naming, special-file integrity) against wiki/EDMD.wiki/; no orphans, no real dead links, no stale claims, no missing/untyped frontmatter, naming and special files all clean
- Fixed 3 reciprocity violations from the prior ingest: EDMD1-EMD<->EDMD4-SYNE1, EDMD1-EMD<->EDMD5-SYNE2, EDMD3-LMNA-Autosomal-Recessive<->EDMD5-SYNE2 were one-way
- Added Edge-Types.md to index_EDMD.md (page existed, was never indexed)
- Promoted LINC complex to its own concept page (LINC-Complex.md) since EDMD1-EMD, EDMD4-SYNE1, and EDMD5-SYNE2 each independently described the same shared mechanism; linked in from all three plus EDMD2-LMNA-Autosomal-Dominant and Publications-EDMD-Corpus, re-ran reciprocity check clean (0 violations)

## [2026-08-17] update | Migrate modified: to timestamp: (OKF)
- by: Mahajabin Mostafa via claude-code
- Replaced modified: with timestamp: (ISO 8601 UTC datetime, dcterms:date/xsd:dateTime) in scripts/kg/local-context.jsonld, matching Google Cloud's Open Knowledge Format spec (June 2026); created: is unaffected
- Backfilled timestamp: on all 14 existing pages using each file's real last-commit datetime (git log -1 --format=%aI), not today's date; index_EDMD.md's stray modified: "2026-08-17" (the field had in fact been used once, on this one page, contrary to the initial assumption that it hadn't) was replaced rather than left dangling
- Updated SCHEMA_EDMD.md: timestamp: added to Required Fields, the modified: documentation replaced with a Provenance timestamp section, and Ingest checklist step 3 now sets timestamp: instead of modified:
- Threaded timestamp: into wiki/init-wiki.sh's create-mode heredocs (Home/index/log/SCHEMA) alongside created:, using `date -u +%Y-%m-%dT%H:%M:%SZ`
