# Domoticz source inventory

2026-12-16 — research only, no architectural selection.

Repository https://github.com/domoticz/domoticz ; development Git tree a8ed2add867f6825445f8148576a8f01d28e467e, not truncated. Repository advertised GPL-3.0; individual file licenses and reuse obligations require audit.

## Measured source sizes (bytes)
- hardware/DomoticzHardware.cpp 53548, .h 10802
- main/RFXNames.cpp 103797, .h 7807
- main/EventSystem.cpp 144702, .h 10011
- main/SQLHelper.cpp 418843, .h 25423
- main/mainworker.cpp 467226, .h 18835
- mcpserver/McpService.cpp 259162, .hpp 7805
- mcpserver/McpSessionRegistry.cpp 5700, .h 1825; McpSseSession.cpp 4790, .h 2138

Tree sizes only, not binary sizes or isolated dependency closures. Source links: https://github.com/domoticz/domoticz/tree/development/main ; https://github.com/domoticz/domoticz/tree/development/mcpserver ; https://github.com/domoticz/domoticz/tree/development/hardware

## Registry and adapters
Examples https://github.com/domoticz/domoticz/blob/development/hardware/XiaomiGateway.cpp ; https://github.com/domoticz/domoticz/blob/development/hardware/RelayNet.cpp ; https://github.com/domoticz/domoticz/blob/development/hardware/EvohomeWeb.cpp show DeviceStatus queries using HardwareID, DeviceID, Unit, Type, and state nValue/sValue; internal row ID separate from protocol identity. No claim of universal identity uniqueness. SQL access from adapters is evidence of coupling in these examples, not proof all adapters share it.

## Rooms and MCP
https://wiki.domoticz.com/Domoticz_API/JSON_URL%27s documents Room Plans, getplans/getplandevices and device/scene membership. Nested physical hierarchy not established. https://github.com/domoticz/domoticz/blob/development/History.txt documents get_rooms and administrative add_room, update_room, delete_room, reorder_rooms, add_room_devices, remove_room_devices, reorder_room_devices. Development history is not evidence of a released version. Inspect tool implementation and enforcement before reuse.

## Alternatives remain open
Full port, selective extraction subject to license compatibility, reference-only design, remote integration, or other implementations. Compare with Webthing-CPP, which covers interaction abstractions but not demonstrated durable inventory. No source copied, build attempted or AROS qualification performed. Next inspect dependency closure, schema, lifecycle and authorization implementation; then Serd/Sord and RIOT. No Matter Express changes.
