# AROS Home Automation

A native, protocol-independent home automation framework for AROS.

## Status
Research and architectural exploration only. No implementation roadmap, ABI, dependencies or license selection is approved yet.

## Objective
Provide a reusable semantic core for devices, capabilities, spatial organization, state and events, accessible to native applications and optionally AI agents through MCP. Keep protocol implementations independent. Matter Express remains unchanged; matter.library is a prospective first adapter. BroadLink, Sonoff and remote platforms are research candidates only.

## Research
See [architectural research](docs/research/semantic-model.md). Prefer reuse of portable C/C++ components where licensing, dependencies and qualification permit.
