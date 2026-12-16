# AROS Home Automation — proposed functional roadmap

2026-12-16. Planning proposal for review, not an approved architecture or implementation authorization. Milestones describe outcomes, not mandatory implementation choices or a strictly serial dependency graph. Matter Express remains unchanged. No new protocol port, ontology, database, language, ABI or dependency is selected.

## Milestones and acceptance gates

| ID | Outcome and deliverables | Candidate acceptance gate |
|---|---|---|
| HA0 | Research inventory, source audits, licensing, alternatives, portability experiments and resource budgets | Pin relevant sources; document dependency closures, license constraints, positive and negative experiments; agree measurable budgets before implementation selection |
| HA1 | Persistent inventory and stable identities for physical/virtual devices and logical entities | Restart, rediscovery and address changes preserve identity and user metadata; duplicate names and multiple endpoints do not collide; failed updates recover consistently |
| HA2 | Spatial hierarchy, served spaces, aliases and logical groups | Move equipment without changing identity; query nested rooms and floors; distinguish served space from physical placement; reject cycles; resolve ambiguous aliases explicitly |
| HA3 | Semantic types, capabilities, properties, units, constraints and extensible catalog | Represent lighting, switching, sensing and unknown vendor capabilities; distinguish optional from supported operations; validate values and units; preserve versioned mappings |
| HA4 | Interaction lifecycle, state and events | Read/write/invoke and subscriptions; invalid input, timeout, cancellation and offline behavior; distinguish desired, acknowledged, observed, unknown and stale state; bounded event delivery |
| HA5 | Extensible adapter lifecycle | Two independent test adapters exercise discovery, identity reconciliation, interaction, errors, cancellation and reconnect without changing domain contract; no requirement for two physical protocol ports |
| HA6 | Real-device interoperability | Discover or register a real device, assign room, read state, execute authorized operation, verify observed result and restart/reconnect; restore original state in controlled tests. Matter is a candidate, not a mandatory dependency; BroadLink/Sonoff remain research leads |
| HA7 | Groups, scenes and conditional automation (scope proposal) | Execute coordinated operations with explicit partial failure and cancellation semantics; evaluate scheduling/rules and existing Flow reuse rather than duplicate generic workflow engines |
| HA8 | Native Zune/MUI administration | User can register, rename, relocate, inspect, operate and remove equipment; responsive progress, errors, permissions and persistence |
| HA9 | Agent integration, spatial context and optional MCP | Resolve explicit room and terminal-default context, ask clarification for ambiguous targets, enforce authority outside model, deny unauthorized operations and verify confirmations; evaluate native and MCP access |
| HA10 | External semantic interoperability (scope proposal) | Demonstrate a selected, legally reusable interchange or external integration profile with round-trip tests and explicit unsupported-field handling; no blanket WoT/RDF conformance requirement |
| HA11 | Integrated qualification and distribution | Repeat restart/recovery, concurrency, malformed input, authorization, resource budgets, packaging and install/uninstall tests on agreed targets; record unqualified platforms and limitations |

## Cross-cutting requirements
Security and permissions from the first relevant gate; no credentials exposed to agents or discovery. Stable identity separate from network address and location. Never infer observed physical state from command transmission alone. User-owned spatial assignments survive rediscovery. Explicit context overrides implicit room context. Record source revisions, licenses, evidence, failures and decisions. Keep generic protocol and agent infrastructure independent. No physical hardware or target architecture beyond available qualification is presumed.

## Research and decision policy
Read [semantic model](research/semantic-model.md), [implementation options](research/implementation-options.md), [WoT runtime](research/wot-runtime-and-qualification.md), [Webthing-CPP audit](research/webthing-cpp-source-audit.md), [Domoticz audit](research/domoticz-source-audit.md), [RDF audit](research/rdf-source-audit.md), [RIOT audit](research/riot-wot-source-audit.md), and [vocabulary coverage](research/vocabulary-reuse-and-coverage.md). Preserve unranked alternatives until evidence and explicit decisions justify selection. Matter XML licensing restrictions require particular care. HA7 and HA10 broaden earlier planning proposals and require scope review. No implementation or experimental qualification completed by this roadmap document.
