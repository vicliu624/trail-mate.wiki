# Trail Mate Wiki

**Language:** English. Chinese version: [[Home (中文)]]

Trail Mate is an offline-first device and software system for outdoor small-team coordination. It is built around low-power handheld devices and covers device firmware, protocol interoperability, offline maps, device UI, hardware adaptation, and companion desktop tooling over USB HostLink. This wiki is meant to explain what the project is trying to do, where its boundaries are, how to use it, and how to maintain or extend it without losing the original design intent.

## Three Questions First

### What is this project

Trail Mate is not a generic LoRa gadget project, and it is not just “Meshtastic with a different UI”. It is closer to a compact field system for disconnected environments: when there is no cellular coverage and relying on a phone is inconvenient or unrealistic, the device should still let a small team read a map, know where they and their teammates are, exchange short messages, and share assembly points, tracks, or field status when needed.

Today the project mainly targets ESP32- and nRF52-class devices, while also leaving room for larger touch targets and desktop companion workflows. On the protocol side it supports more than Meshtastic and MeshCore. The repository already includes device-side `LXMF` mode and `RNode Bridge` mode on top of an RNode-compatible carrier path. The point, however, is still stable access for outdoor collaboration, not collecting as many protocol names as possible.

### What problem does it solve

Trail Mate is not trying to answer “how many features can fit on LoRa”. It is trying to answer a more specific question: when a team moves into mountains, forest, remote work sites, patrol routes, or other weak-network environments, how can they still complete the most important coordination tasks under tight limits on battery, bandwidth, screen size, and input methods.

That is why the project prioritizes offline maps, text communication, position sharing, team views, track handling, and practical troubleshooting paths. It does not prioritize cloud-heavy workflows, flashy interaction, or generic features that do not materially improve field coordination. The project favors something that is understandable, dependable, and operationally useful over something that merely looks feature-rich.

### What should a first-time user read first

If this is your first time touching Trail Mate, this reading order works well:

1. `[[0. Why This Exists]]`: understand the target scenario, and what the project is intentionally not trying to be.
2. `[[1. Quick Start]]`: get from firmware to first boot, first configuration, first message, and first map view.
3. `[[2. Supported Hardware]]`: check whether your device is actually a good entry target and what caveats it has.
4. `[[3. Installation & Flashing]]`: use this when you need the full flashing, driver, partition, or resource-placement workflow.
5. `[[3.5 Configuration Guide]]`: understand what protocol, region, carrier settings, GPS, map, and debug options really change.
6. `[[5. Offline Maps]]`: use this when preparing SD-card tiles, contour layers, KML routes, or track files.

If you are developing, adapting a new board, or debugging interoperability, continue with `[[4. Protocols & Data]]`, `[[4.1 Reticulum, LXMF and RNode Bridge]]`, `[[9. Build from Source]]`, `[[10. Codebase Overview]]`, `[[11. Architecture]]`, `[[13. FAQ]]`, `[[14. Troubleshooting]]`, and `[[15. Logging and Debugging]]`. For project direction, collaboration boundaries, and licensing, see `[[16. Roadmap]]`, `[[17. Contributing]]`, and `[[18. License and Third-Party]]`.

## Project Positioning

Trail Mate is built around one core scenario: outdoor small teams coordinating under disconnected conditions. It is not a general-purpose IoT controller, and it is not a phone accessory that assumes the real workflow lives elsewhere. The device itself is expected to handle map reading, communication, status confirmation, and basic input. That design choice drives the whole project.

It also explains the trade-offs. Maps are offline-first and north-up. Communication focuses on text and position-oriented data. Team features revolve around joining, member visibility, team waypoints, and assembly points. Hardware adaptation favors stable radio behavior, independent input, battery life, and maintainability. Some capabilities come directly from protocol interoperability, while others are project-specific extensions for field coordination. The wiki calls out that difference explicitly.

## Core Capabilities

### Offline maps and positioning

Devices can read offline tiles from SD card. The current map layout revolves around `OSM`, `Terrain`, and `Satellite` base layers, with contour overlay support. The map view stays north-up and does not rotate. The goal is to reduce cognitive load and rendering cost on constrained devices, not to recreate a phone navigation app. Track recording, KML route loading, and the GPS status views are part of the same capability chain.

### Communication and protocol interoperability

Trail Mate currently supports LoRa-based text communication across several protocol roles: Meshtastic, MeshCore, device-side `LXMF`, and `RNode Bridge`. The important boundary is that interoperability is not the same thing as full feature parity with every upstream ecosystem, and it is not an automatic multi-protocol mesh that mixes everything together at runtime. `LXMF` is a native device-side Reticulum/LXMF mode. `RNode Bridge` is a modem and bridge role for an external Reticulum host. Team waypoints and assembly points already exist inside Trail Mate, but Meshtastic native waypoint interoperability is still not complete.

### Team coordination

Team mode is one of the project’s main differentiators. Nearby team formation currently uses `ESP-NOW` for pairing and TeamKey exchange, then shifts to `LoRa` for runtime team communication. Team chat, member lists, shared positions, team waypoints, assembly points, map views, and track snapshots are organized around one practical goal: keeping a field team visible to itself, able to coordinate, and able to reconstruct what happened later.

### Hardware adaptation and companion tools

Trail Mate is not a firmware for one board only. The repository already includes multiple real build targets, including keyboard-first handhelds, resource-constrained monochrome devices, and larger-screen bring-up targets. `Trail Mate Center` exists as a separate companion repository for USB HostLink connectivity, offline map preparation, message and event viewing, and raw-frame troubleshooting. It is not the firmware, but it is part of the same operational workflow.

## Current Maturity

The most practical daily-use and validation targets remain `LILYGO T-LoRa-Pager (SX1262)` and `LILYGO T-Deck`. Those two paths cover the project’s most complete map, chat, and sharing UI loops today, and they are the best starting point for understanding how the system actually behaves.

`GAT562 Mesh EVB Pro` is also an important target, but as a deliberately trimmed, resource-constrained monochrome route. `T-Deck Pro`, `T-Watch S3`, `M5Stack Tab5`, and `T-Display P4` all have repository integration or bring-up paths, but they do not all have the same maturity level. In Trail Mate, “there is a build target” does not mean “every device supports the same surface area”.

## Who It Is For

If you want a device system that can still provide positioning, short-message communication, and small-team coordination in weak-network outdoor conditions, Trail Mate is worth a closer look. It is especially relevant for hiking, camping, overlanding, patrol, field support, and similar scenarios where lightweight offline coordination matters.

It is also relevant for developers interested in offline maps, LoRa protocol interoperability, limited-device UI, and multi-hardware support on ESP32- and nRF52-class hardware.

If your expectation is high-bandwidth multimedia communication, a full smartphone replacement, or a workflow centered on cloud services and always-on public networking, this project is not trying to meet that need.

## Wiki Navigation

### First-time users

- `[[0. Why This Exists]]`: project positioning, scenario boundaries, and the reasoning behind the trade-offs.
- `[[1. Quick Start]]`: the shortest path from firmware to working device.
- `[[2. Supported Hardware]]`: support status and known hardware caveats.
- `[[3. Installation & Flashing]]`: flashing, drivers, resources, and first initialization.
- `[[3.5 Configuration Guide]]`: what protocol, wireless, GPS, map, and debug settings actually change.
- `[[5. Offline Maps]]`: offline maps, tile format, directory structure, and common display problems.

### Communication and collaboration

- `[[4. Protocols & Data]]`: the boundary between Meshtastic, MeshCore, Reticulum/LXMF, and project-specific extensions.
- `[[4.1 Reticulum, LXMF and RNode Bridge]]`: how device-side `LXMF` differs from `RNode Bridge`.
- `[[6. Trail Mate Center]]`: the relationship between the device and the companion desktop tool.
- `[[7. Team Features]]`: shared position, team waypoints, team state, and why Team is not just chat.
- `[[8. UI Overview]]`: major pages, input methods, and device-specific interaction differences.

### Development and maintenance

- `[[9. Build from Source]]`: development environment, build commands, and resource preparation.
- `[[10. Codebase Overview]]`: repository layout, module responsibilities, and where to look first.
- `[[11. Architecture]]`: system layering, protocol adaptation, board adaptation, and data boundaries.
- `[[12. Design Decisions]]`: why the project keeps certain capabilities and avoids others.
- `[[16. Roadmap]]`: current direction, active lines of work, and areas not currently prioritized.
- `[[17. Contributing]]`: contribution boundaries for issues, PRs, docs, and hardware adaptation.
- `[[18. License and Third-Party]]`: license, commercial-use caveats, and map-resource boundaries.

### Troubleshooting

- `[[13. FAQ]]`: short answers to recurring questions.
- `[[14. Troubleshooting]]`: symptom-based troubleshooting steps.
- `[[15. Logging and Debugging]]`: serial logs, module prefixes, and what to attach to an issue.

## Information Still Worth Expanding

The entry pages already cover the main lines of understanding, use, maintenance, expansion, and troubleshooting. The most valuable next splits are device-specific subpages, protocol-specific boundary pages, and a more detailed record of third-party dependencies and map data sources.
