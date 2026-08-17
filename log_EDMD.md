---
type: index
up: "[[Home_EDMD]]"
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
