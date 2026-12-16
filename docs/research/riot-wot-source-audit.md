# RIOT WoT source audit

2026-12-16 — research only; no architecture selected.

W3C report https://w3c.github.io/wot-discovery/testing/report.html identifies RIOT TD exposer, CoAP/DTLS and TM/TD-to-C generation. Example repo https://github.com/namib-project/wot-nodes tree 53055f107c9c1fd1edb0e05ec9ffe65c100525c4; README dual LGPL-2.1 OR MIT for example applications. .gitmodules identifies https://github.com/namib-project/RIOT branch wot_gcoap, pinned submodule commit 5bfe8edbaa941a50be3f2e52937090aae40ec1ad. Core files inspected at that commit explicitly LGPL v2.1, not necessarily MIT.

## Measured source bytes
Core C: wot.c 18078, serialization.c 52268, io.c 3849, json_writer.c 3651 = 77846 bytes. Public net/wot.h 37511 bytes. CoAP implementation 22289 bytes. Python generator: generate_coap.py 18501, webofthings.py 17349, wot_structs.py 44095 = 79945 bytes. Other headers/build files excluded from these subtotals. Source tree https://github.com/namib-project/RIOT/tree/5bfe8edbaa941a50be3f2e52937090aae40ec1ad/sys/net/wot and https://github.com/namib-project/RIOT/tree/5bfe8edbaa941a50be3f2e52937090aae40ec1ad/dist/tools/wot.

## Source findings
wot.c uses RIOT msg.h and standard C headers; serialization.c uses RIOT debug.h and WoT serialization headers; io.c uses standard C and WoT headers. Storage filesystem.c and flash.c each 251 bytes and contain only license comments: persistence not implemented in these files. No proof of generic TD consumer, runtime JSON parser, spatial registry or complete current TD 1.1 conformance. Example README describes compile-time models with runtime TD serialization; older well-known path differs from current report. Evaluate version differences.

Alternatives: generated C, dynamic runtime interpretation, hybrid, selective extraction or reference-only. Generator can potentially run on host rather than AROS; untested. No build, resource measurement or license compatibility decision. WoTCpp still listed at https://www.w3.org/WoT/developers/tools but original source not located in this round. No Matter Express changes.
