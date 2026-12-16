# Webthing-CPP source audit

2026-12-16 — exploratory, no selection.

Source: https://github.com/bw-hro/webthing-cpp/tree/master/include/bw/webthing ; Git tree 00bfb4fe42493ade9f16c1f0f728cac517b837ae (tree SHA, not commit). README MIT/C++17/header-only. vcpkg package 1.2.0 https://vcpkg.io/en/package/webthing-cpp.html ; not necessarily same revision as master. W3C compatibility is an open question (https://github.com/bw-hro/webthing-cpp/issues/7).

Measured tree bytes: action 5896, constants 242, errors 1089, event 1436, json 319, json_validator 699, mdns 41310, property 4374, server 32749, storage 5266, thing 12033, utils 8820, value 1331, version 256, webthing 6595. Total 122419 bytes; server+mdns 74059 bytes; six candidate model headers 30336 bytes. Excludes dependencies/tests/examples; not binary size.

Direct header inspection on master: Thing includes action/constants/event/json/property/storage; property includes errors/json_validator/utils/value; action and event include json/utils; Value uses functional/optional; storage uses deque/vector/mutex and ring buffers, not demonstrated durable persistence. Utils includes chrono, iostream, mutex, random, regex, thread. Umbrella webthing.hpp includes server and mdns; candidate core headers do not directly include either. JSON schema validator header conditionally includes nlohmann/json-schema.hpp. Core depends on C++ standard library and JSON; extraction feasibility, transitive includes, exceptions, threading, allocation and AROS ABI remain to be tested. No compile or memory measurement performed.

Coverage: device model, properties, actions, events, value callbacks and bounded history are evidenced; durable inventory, spatial hierarchy, protocol adapter lifecycle and agent authorization are not established by this audit. Full port, partial extraction, reference-only use and other candidates remain open.

## Reference index
- Standards: https://www.w3.org/TR/wot-thing-description/ ; https://www.w3.org/TR/wot-scripting-api/ ; https://www.w3.org/TR/wot-discovery/ ; https://saref.etsi.org/ ; https://docs.brickschema.org/brick/relationships.html ; https://project-haystack.org/
- Platforms: https://github.com/home-assistant/core ; https://github.com/openhab/openhab-core ; https://github.com/domoticz/domoticz ; https://github.com/project-chip/connectedhomeip
- Native candidates: https://github.com/bw-hro/webthing-cpp ; https://github.com/drobilla/serd ; https://github.com/drobilla/sord ; https://github.com/namib-project/wot-nodes ; https://sqlite.org/
- Directories and agents: https://github.com/TinyIoT/thing-directory ; https://github.com/oeg-upm/wot-hive ; https://github.com/thingctx/thingctx ; https://www.w3.org/WoT/developers/tools
- Qualification: https://github.com/w3c/wot-testing

Index links other than Webthing-CPP are prior research leads, not newly audited. See semantic-model.md, implementation-options.md and wot-runtime-and-qualification.md for remaining leads. Next: audit Domoticz, Serd/Sord and RIOT source, verify licenses and pin commits. No architectural choice.
