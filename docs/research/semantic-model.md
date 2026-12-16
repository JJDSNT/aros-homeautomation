# Semantic home automation research

2026-12-16 — exploratory, not an approved design.

## Candidate model
Stable identities independent of names, IP addresses and location; residence and nested spaces; equipment and logical entities; typed properties, actions and events; aliases and logical groups independent of physical containment. Distinguish installed location from served space and controller from controlled equipment. User-owned location assignments must survive rediscovery and offline devices. Adapter metadata is a suggestion, not authority. Voice terminals may supply a default room; explicit locations override it. Ambiguous targets require clarification.

Separate persistent inventory from observed runtime state, including unknown, stale and unavailable states. Never infer confirmed physical state from an IR transmission. Distinguish desired state, command acknowledgement and observed state. Use bounded asynchronous operations, cancellation, subscriptions and authorization at execution. Keep credentials in backend-specific storage; do not expose them through semantic discovery.

## References and hypotheses
- [Home Assistant](https://github.com/home-assistant/core): device/entity/area registries, state and events; [MCP server](https://www.home-assistant.io/integrations/mcp_server/).
- [openHAB](https://github.com/openhab/openhab-core): Things, Channels, Items, Bindings and [semantic model](https://www.openhab.org/docs/tutorial/model.html).
- [W3C WoT Thing Description 1.1](https://www.w3.org/TR/wot-thing-description/): properties, actions, events, typed schemas and semantic annotations. Its examples explicitly combine WoT and SAREF. Evaluate native internal representation and optional interchange; do not claim conformance without validation.
- [ETSI SAREF](https://saref.etsi.org/), including SAREF4BLDG: semantic vocabulary and building spaces.
- [Brick](https://docs.brickschema.org/brick/relationships.html): location versus service and control relationships.
- [Project Haystack](https://project-haystack.org/): typed tags and references.
- [Domoticz](https://github.com/domoticz/domoticz): C++ implementation candidate; audit GPL implications and isolate dependencies before reuse.
- [EdgeX Foundry](https://github.com/edgexfoundry): declarative device profiles.
- [Matter SDK](https://github.com/project-chip/connectedhomeip): device types, endpoints, clusters and optional spatial metadata; do not assume all devices expose location.

## Architecture to evaluate
Native semantic core with optional persistence (SQLite candidate), adapter contract and independent clients (Zune, Flow, KITT, MCP server). MCP is not required for native access. Generic agents.library and mcp.library remain domain-agnostic. Remote Home Assistant/openHAB integration is a separate candidate, not a required backend.

## Next research
Verify exact source revisions, licenses, code sizes and dependencies for native WoT implementations (including reported WoTCpp candidate, not yet verified), Domoticz and other portable components. Compare vocabulary reuse and lightweight relational/graph representations; test hierarchical queries, aliases, multi-endpoint devices, identity reconciliation, import/export and permissions. Examine MCP tool contracts and event delivery in existing systems. Establish measurable resource budgets and acceptance criteria before selecting implementation or roadmap.

No code port, dependency choice, ontology conformance or hardware qualification has been established. Prior conversational findings are research leads and require source-level verification.
