# Vocabulary reuse and functional coverage

2026-12-16 — research only; no architecture selected.

## Semantic content sources
- ETSI SAREF portal https://saref.etsi.org/ ; SAREF4BLDG 2.1.1 https://saref.etsi.org/saref4bldg/v2.1.1/ published 2025-04-24 imports Core 4.1.1 https://saref.etsi.org/core/v4.1.1/ ; sources https://saref.etsi.org/sources/saref4bldg/ . Consider Core, BLDG, ENER, ENVI, WATR and SYST. Verify ontology artifact licenses separately from specification text.
- Brick https://github.com/BrickSchema/Brick BSD-3-Clause repository; third-party analysis https://www.axioth.com/en/ontologies/brick reports nightly 1.5.0 artifact parsed 2026-12-01, 1284 classes, 92 properties, 62579 triples, 2135391 bytes. Not independently reproduced; not a pinned stable release.
- Haystack https://project-haystack.org/doc/docHaystack/index version 4.0.0 documentation dated 2026-10-15 declares AFL-3.0; defs, namespaces, relationships, prototypes, JSON/CSV/RDF formats. Verify individual artifacts before redistribution.

## Matter data-model inventory
Pinned SDK commit 3bcdd56ba54fb88b2afb4bfef575014671df7aa7, https://github.com/project-chip/connectedhomeip/tree/3bcdd56ba54fb88b2afb4bfef575014671df7aa7/data_model/1.6.1 . Complete recursive tree: clusters 127 XML / 1570186 bytes; device_types 92 / 455806; globals 5 / 36199; namespaces 28 / 123130. Total 252 XML / 2185321 bytes. Counts are files, not necessarily distinct supported capabilities.

Inspected https://github.com/project-chip/connectedhomeip/blob/3bcdd56ba54fb88b2afb4bfef575014671df7aa7/data_model/1.6.1/device_types/DimmableLight.xml . Its CSA notice restricts redistribution, adaptation and derivative works and grants limited internal use. Do not assume repository-wide Apache-2.0 covers these documents. No XML copied or transformed here. Audit per-file terms and seek appropriate permissions before any extraction or distribution. Runtime capability discovery and independently authored mappings remain research alternatives, not legal clearance.

## Unranked coverage matrix
| Reference | Primary demonstrated or documented coverage | Not established by current research |
|---|---|---|
| SAREF/BLDG | Domain vocabulary and relationships | Runtime registry and execution |
| Brick/Haystack | Building metadata, relationships | Native AROS runtime |
| WoT TD/TM | Interaction descriptions and templates | Native persistence |
| Webthing-CPP | Device interaction classes | Durable spatial registry |
| RIOT WoT | C model and serialization/code generation | Generic consumer and durable registry |
| Serd/Sord/Zix | RDF I/O, graph indexing, data structures | Domain execution and persistence |
| SQLite | Relational persistence and queries | Domain semantics |
| Domoticz | Registry, rooms, adapters, events, MCP | Isolated portable core |
| Home Assistant/openHAB | Semantic registry, automation and integrations | Native port |
| Matter | Protocol-specific device capabilities | Universal cross-protocol semantic registry |
| thingctx | Agent tool generation and authorization (documentary lead) | Native port |

Options: full vocabularies, subsets, generated tables, external identifiers, on-demand extensions, independently authored mappings, hybrid. Evaluate versioning, licensing, language aliases, units, feature constraints, read/write/invoke distinctions, optional capabilities and unknown vendor extensions. No architecture, dependency or roadmap approved; no builds or memory tests performed. No Matter Express changes.
