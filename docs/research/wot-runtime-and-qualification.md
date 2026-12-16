# WoT runtime, directory and qualification research

2026-12-16 — research only; no architectural decisions or approved roadmap.

## Verified documentary references
- W3C deliverables: https://www.w3.org/WoT/developers/documentation — Architecture 1.1, TD 1.1 and Discovery recommendations dated 2023-12-05; TD 2.0 working draft.
- https://www.w3.org/TR/wot-scripting-api/ — informative interaction API reference: read/write/observe properties, invoke actions, subscribe/unsubscribe events, exposed handlers. Evaluate concepts for native API without mandating WebIDL or conformance.
- https://w3c.github.io/wot-discovery/testing/report.html and https://w3c.github.io/wot-architecture/testing/report11.html — independent implementation evidence, not proof of AROS portability.
- RIOT WoT: C structures, serialization, TM/TD code generation, CoAP/DTLS; example repository https://github.com/namib-project/wot-nodes. Report describes a fork, not necessarily current upstream. Compare generated, dynamic and hybrid models.
- TinyIoT https://github.com/TinyIoT/thing-directory — layered storage, DNS-SD, notifications, JSONPath, access rules and OIDC per report. WoT Hive https://github.com/oeg-upm/wot-hive — semantic directory. SparTDD Python/Flask and Jena Fuseki. Additional leads: Zion, LinkSmart, Eclipse Domus, VOStack, Shadow Thing, Thing Model Catalog.
- https://www.w3.org/WoT/developers/tools — lists WoTCpp, thingctx, ESP32 runtime and other tools. thingctx is an agent-tool and authorization research lead; exact code/license/dependencies still require audit. Distinguish Thing Models (reusable templates) and Thing Descriptions (instances).
- https://github.com/bw-hro/webthing-cpp — README confirms MIT, C++17, header-only, uWebSockets, nlohmann/json, schema validator, mdns, optional TLS. Extraction feasibility remains unverified.
- https://github.com/w3c/wot-testing/tree/main/tools — Playground, TestBench, simulator, report generator, W-ADE; external qualification candidates, no need to assume native ports.

## Outcome-oriented planning inventory (not approved milestones)
Research and component audit; stable identity and inventory; spatial relationships and aliases; typed capabilities and observed state; asynchronous interactions and events; adapter lifecycle; real-device interoperability; administration; agent access and authorization; recovery and resource qualification. Evaluate each independently of implementation choices. Test duplicate names, relocation, rediscovery, offline/stale state, invalid inputs, denied operations, cancellation, restart and event delivery. No new Matter Express requirements.

## Remaining work
Pin source revisions, inspect native source boundaries and count code, audit licenses and dependencies, run experimental builds and measure resource use. No source-level audit or AROS qualification was completed in this round. All alternatives remain open.
