# Implementation options — research inventory

2026-12-16. Status: exploratory. No architecture, dependency, language, persistence mechanism, ontology or port is selected by this document. Earlier conversational preferences are not decisions. Candidate claims require source-level verification.

## Interaction and semantic models
- W3C WoT Thing Description 1.1: properties, actions, events, schemas, JSON-LD contexts and validation artifacts; evaluate native representation, interchange-only support or conformance. https://www.w3.org/TR/wot-thing-description/ and https://github.com/w3c/wot-thing-description
- ETSI SAREF and SAREF4BLDG: vocabulary and spatial relationships; evaluate direct vocabulary reuse, mappings or independent internal representation. https://saref.etsi.org/
- openHAB and Home Assistant: hierarchical locations, equipment/entity registries, aliases, state, events and voice context; compare rather than select. Brick and Haystack: typed relationships, tags and distinction between physical location and served area.

## Candidate reusable implementations
| Candidate | Possible use | Questions to resolve |
|---|---|---|
| [Webthing-CPP](https://github.com/bw-hro/webthing-cpp) | C++ device/property/action/event classes; full port or isolated extraction | Verify MIT license, C++17, header-only boundaries, source size, coupling to uWebSockets, nlohmann/json, schema validator, mDNS and optional TLS; WebThings API is not automatically W3C WoT compliant |
| WoTCpp | Native WoT implementation reported in W3C catalog | Locate original repository, verify identity, license, maintenance and dependencies |
| [Serd](https://github.com/drobilla/serd) | RDF parsing and serialization, optional interchange | Verify ISC license, formats, build dependencies and reported small footprint; measure on AROS |
| [Sord](https://github.com/drobilla/sord) | In-memory RDF graph and relationship queries | Verify ISC license, Serd and other dependencies, query facilities and memory cost |
| [Domoticz](https://github.com/domoticz/domoticz) | Native device representation, adapters, persistence and events | Audit GPL obligations, isolability, source size and dependencies |
| [SQLite](https://sqlite.org/) | Persistent inventory, relationships and recursive queries | Evaluate existing AROS work, locking, transactions, recovery and footprint |

## Storage alternatives (unranked)
1. Relational SQLite model with typed relationships and recursive spatial queries.
2. In-memory RDF graph (e.g. Sord) with serialization (e.g. Serd) and a separately evaluated persistence strategy.
3. Native typed records and indexes with a lightweight persistence format.
4. Hybrid internal representation with optional RDF/JSON-LD or WoT interchange. Avoid assuming a second runtime store is necessary.

## Integration alternatives (unranked)
Native library API, optional domain MCP server, direct agent tools, remote Home Assistant/openHAB adapters, and native protocol adapters. Compare shared tool contracts versus separate bindings. Existing AROS mcp.library, dnssd.library, matter.library and Zune/MUI are potential reuse points, not newly mandated dependencies. Matter Express scope is unchanged.

## Evaluation before decisions
Pin source revisions; measure core and full source sizes; inspect licenses and transitive dependencies; test isolation and AROS build feasibility; measure memory and latency; compare identity reconciliation, hierarchy, aliases, typed capabilities, state freshness, events, authorization, persistence and interoperability. Distinguish upstream-reported figures from measurements. Record negative results. No candidate has been qualified by this research round.

Do not turn this inventory into an approved architecture or implementation roadmap without a subsequent explicit decision.
