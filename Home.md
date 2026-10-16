# Trail Mate Wiki

**Language:** English.

## Start with an offline route

Trail Mate 1.0.0 combines maps, route planning and field messaging on a handheld.
Prepare the area in Center, choose an origin and destination in Tracker, save a
`.tmroute` plan, then follow it in Map without an Internet connection. See
[[24. Offline Navigation and Map Controls]] for the full workflow and board limits.

The browser can manage device settings, maintain Geocaches and publish signed
trails under your device identity. Those workflows are explained in
[[21. Trails and Decentralized Sharing]], [[22. Web Device Management]] and
[[23. Device Identity and Sharing Privacy]]. For the new widget screen, Pager
keys, MP3 playback and radio/brightness controls, see [[25. Music, Widgets and Daily Controls]].

Trail Mate now brings together device-held identity, decentralized Geocaching,
and KML trail sharing. The browser uses a connected device as its author: plug
it in over USB, edit configuration or outdoor content, and authorize signatures
without registering a website account. The computer carries browser Reticulum
traffic; the device's selected chat/RF protocol does not determine this access.

Start with [[21. Trails and Decentralized Sharing]], [[22. Web Device Management]],
and [[23. Device Identity and Sharing Privacy]] for the new workflows. Your own
drafts and device recordings remain distinct from trails shared by other authors.
Use the map, directory-supplied administrative regions, or a copied publication ID
to find shared trails.

For device-side route calculation, saved navigation plans, POI endpoint search,
the separate Map Menu/Team menus and touch Help dismissal, see
[[24. Offline Navigation and Map Controls]]. Wio L2 navigation and menu acceptance
is complete; other boards retain their own hardware-validation status.

**Release delivery:** these guides describe the 1.0.0 feature set. Hardware
acceptance is recorded per board; published firmware and installation files are
listed on the release page.
The global discovery catalog described in the trail guide contains 251
country/region parents and 4,596 first-level administrative units. Check
[Releases](https://github.com/vicliu624/trail-mate/releases) for published firmware.

Independent directories and portable files reduce reliance on one account
platform. Public routes, recording times and author identities can still be
saved or analysed by recipients. Read the privacy guide before sharing.

For third-party geocaching clients, publishers and directory operators, see [[20. Geocaching Developer Guide]] and [[20.1 Geocaching Wire Format and Signed Records]].

For device network access, automatic gateway discovery, persistent failover and TCP IFAC setup, see [[4.1.1 Reticulum Settings|Reticulum Discovery, Gateways and IFAC]].

Trail Mate is an independent MCU-class handheld terminal that is close to a decentralized phone. Anonymous operation, decentralization, offline operation, and TAK awareness are its four core capabilities. Identity, contacts, messages, positioning, offline maps, tracks, markers, and collaboration live on the device; phones, cloud services, and desktop tools are optional rather than prerequisites.

It begins with distrust of an application ecosystem in which identity, communication, location, relationships, and behavior accumulate inside a few platforms. People are asked to extend more trust while receiving less ability to observe, challenge, or leave. Trail Mate reduces the number of centers required for basic communication and returns part of digital ownership and decision-making to the person carrying the edge device. See [[0. Why This Exists#Why We Built It|Why We Built It]].

## Three Questions First

### What is this project

Trail Mate is not a generic LoRa gadget or “Meshtastic with a different UI”. It is close to a decentralized phone: identity and data remain local, and without cellular service, Internet access, or another phone, users can still manage contacts, read maps, exchange messages, and share position or field awareness within authorized relationships.

Today the project spans ESP32 and nRF52 firmware as well as Linux shells. The embedded routes cover keyboard-first, small monochrome, and large touch devices; the repository also contains an active GTK uConsole shell, a Linux simulator, and a Cardputer Zero adaptation path. In addition to Meshtastic and MeshCore, it provides a device-side `Reticulum` mode with LXMF messaging and integrated LoRa, Wi-Fi TCP Client, and AutoInterface carriers. The point is stable access for outdoor collaboration, not collecting protocol names.

### What problem does it solve

Trail Mate is not trying to answer “how many features can fit on LoRa”. It is trying to answer a more specific question: when a team moves into mountains, forest, remote work sites, patrol routes, or other weak-network environments, how can they still complete the most important coordination tasks under tight limits on battery, bandwidth, screen size, and input methods.

That is why anonymous operation, decentralization, offline operation, and TAK are the four product pillars. Maps, messaging, contacts, controlled position sharing, Team, tracks, and diagnosis are parts of those pillars rather than a loose feature list. The MCU feature set is defined and will not expand through new major product domains.

### What should a first-time user read first

If this is your first time touching Trail Mate, this reading order works well:

1. `[[0. Why This Exists]]`: understand the target scenario, and what the project is intentionally not trying to be.
2. `[[1. Quick Start]]`: get from firmware to first boot, first configuration, first message, and first map view.
3. `[[2. Supported Hardware]]`: check whether your device is actually a good entry target and what caveats it has.
4. `[[3. Installation & Flashing]]`: use this when you need the full flashing, driver, partition, or resource-placement workflow.
5. `[[3.5 Configuration Guide]]`: understand what protocol, region, carrier settings, GPS, map, and debug options really change.
6. `[[3.6 Settings Backup and Restore|3.6 SD Configuration Lifecycle and Reset]]`: understand SD-first authority, recovery, and factory-reset behavior.
7. `[[5. Offline Maps]]`: use this when preparing SD-card tiles, contour layers, KML routes, or track files.

If you are developing, adapting a new board, or debugging interoperability, continue with `[[4. Protocols & Data]]`, `[[4.1 Reticulum, LXMF and RNode Bridge]]`, `[[9. Build from Source]]`, `[[10. Codebase Overview]]`, `[[11. Architecture]]`, `[[13. FAQ]]`, `[[14. Troubleshooting]]`, and `[[15. Logging and Debugging]]`. For project direction, collaboration boundaries, and licensing, see `[[16. Roadmap]]`, `[[17. Contributing]]`, and `[[18. License and Third-Party]]`.

## Project Positioning

Trail Mate is an independent MCU terminal close to a decentralized phone, with disconnected personal communication and small-team awareness as its main scenario. It is not a general IoT controller or a phone accessory. The device owns identity, contacts, and data and performs mapping, communication, positioning, state confirmation, and input itself.

The four core capabilities are anonymous operation, decentralization, offline operation, and TAK. TAK here means the on-device team/tactical awareness loop; it does not automatically claim ATAK, WinTAK, or CoT interoperability. Maps, messaging, position, Team, and protocol access must serve these pillars, and maintenance may not turn position sharing into default-public or cloud-dependent reporting.

## Core Capabilities

### Offline maps and positioning

Devices can read offline tiles from SD card. The current map layout revolves around `OSM`, `Terrain`, and `Satellite` base layers, with contour overlay support. The map view stays north-up and does not rotate. The goal is to reduce cognitive load and rendering cost on constrained devices, not to recreate a phone navigation app. Track recording, KML route loading, and the GPS status views are part of the same capability chain.

### Communication and protocol interoperability

Trail Mate supports Meshtastic, MeshCore, and device-side Reticulum. Reticulum includes an on-device LXMF loop for direct and shared-destination chat, discovery and paths, the Network view, bounded Nomad/Micron pages, and Trail Mate Team appdata over LoRa or IP interfaces. Interoperability is not complete desktop parity and the device does not mix all protocols automatically. USB RNode/KISS is an advanced external-host HostLink capability, not a fourth protocol in the settings selector.

### TAK and Team coordination

TAK is one of the product’s core capabilities. Nearby team formation uses `ESP-NOW` for pairing and TeamKey exchange, then shifts to `LoRa` for runtime communication. Team chat, member lists, controlled position sharing, waypoints, assembly points, map views, and track snapshots form one on-device awareness loop rather than optional pages around chat.

### Hardware adaptation and companion tools

Trail Mate is not a firmware for one board only. The repository already includes multiple real build targets, including keyboard-first handhelds, resource-constrained monochrome devices, and larger-screen bring-up targets. `Trail Mate Center` exists as a separate companion repository for USB HostLink connectivity, offline map preparation, message and event viewing, and raw-frame troubleshooting. It is not the firmware, but it is part of the same operational workflow.

## Current Maturity

### Platform scope update

The embedded field-reference targets remain T-LoRa-Pager SX1262 and T-Deck. The current repository also has active Linux simulator and GTK uConsole build routes, plus a Cardputer Zero adaptation path. The target matrix distinguishes build availability from product maturity and from pending hardware validation.


For embedded field use, the most practical daily-use and validation targets remain `LILYGO T-LoRa-Pager (SX1262)` and `LILYGO T-Deck`. Those two paths cover the project’s most complete map, chat, and sharing UI loops today, and they are the best starting point for understanding the handheld system. They are not, however, the whole system boundary: Linux is now an active engineering route, rather than merely a future placeholder.

`GAT562 Mesh EVB Pro` and `T-Echo-Lite-KeyShield` are important resource-constrained nRF52 routes. `T-Deck Pro`, `T-Watch S3`, `M5Stack Tab5`, `T-Display P4 TFT`, `T-Display P4 AMOLED`, and Cardputer Zero have different levels of integration or hardware-validation evidence. The Linux simulator and GTK uConsole shell have active build routes. In Trail Mate, “there is a build target” does not mean “every device supports the same surface area” or has completed hardware validation.

## Who It Is For

If you want a device system that can still provide positioning, short-message communication, and small-team coordination in weak-network outdoor conditions, Trail Mate is worth a closer look. It is especially relevant for hiking, camping, overlanding, patrol, field support, and similar scenarios where lightweight offline coordination matters.

It is also relevant for developers interested in offline maps, LoRa protocol interoperability, limited-device UI, and multi-hardware support on ESP32- and nRF52-class hardware.

If you expect cellular-smartphone broadband media, an app store, public social networking, or a cloud-dependent coordination platform, this project is not trying to meet that need. “Close to a decentralized phone” describes local ownership of identity, communication, contacts, position, and awareness; it does not recreate the mobile Internet.

## Wiki Navigation

### First-time users

- `[[0. Why This Exists]]`: project positioning, scenario boundaries, and the reasoning behind the trade-offs.
- `[[1. Quick Start]]`: the shortest path from firmware to working device.
- `[[2. Supported Hardware]]`: support status and known hardware caveats.
- `[[3. Installation & Flashing]]`: flashing, drivers, resources, and first initialization.
- `[[3.5 Configuration Guide]]`: what protocol, wireless, GPS, map, and debug settings actually change.
- `[[3.6 Settings Backup and Restore|3.6 SD Configuration Lifecycle and Reset]]`: SD working-configuration authority, recovery, and reset behavior.
- `[[5. Offline Maps]]`: offline maps, tile format, directory structure, and common display problems.

### Communication and collaboration

- [[21. Trails and Decentralized Sharing]]: your library, shared-map discovery,
  trail details, KML maintenance, copyable IDs, publication and archiving.
- [[22. Web Device Management]]: USB connection, readable configuration controls,
  review, save/readback, backups and device identity maintenance.
- [[23. Device Identity and Sharing Privacy]]: device custody, independent
  gateways/directories, local data and the visibility of public sharing.

- `[[4. Protocols & Data]]`: the boundary between Meshtastic, MeshCore, Reticulum/LXMF, and project-specific extensions.
- `[[4.1 Reticulum, LXMF and RNode Bridge]]`: Reticulum features, interfaces, configuration, storage, and compatibility boundaries.
- `[[6. Trail Mate Center]]`: the relationship between the device and the companion desktop tool.
- `[[7. Team Features]]`: shared position, team waypoints, team state, and why Team is not just chat.
- `[[8. UI Overview]]`: major pages, input methods, and device-specific interaction differences.

### Development and maintenance

- `[[9. Build from Source]]`: development environment, build commands, and resource preparation.
- `[[10. Codebase Overview]]`: repository layout, module responsibilities, and where to look first.
- `[[11. Architecture]]`: system layering, protocol adaptation, board adaptation, and data boundaries.
- `[[12. Design Decisions]]`: why the project keeps certain capabilities and avoids others.
- `[[16. Roadmap]]`: maintenance scope, non-negotiable constraints, and review rules after MCU feature freeze.
- `[[17. Contributing]]`: contribution boundaries for issues, PRs, docs, and hardware adaptation.
- `[[18. License and Third-Party]]`: license, commercial-use caveats, and map-resource boundaries.

### Troubleshooting

- `[[13. FAQ]]`: short answers to recurring questions.
- `[[14. Troubleshooting]]`: symptom-based troubleshooting steps.
- `[[15. Logging and Debugging]]`: serial logs, module prefixes, and what to attach to an issue.

## Information Still Worth Expanding

The entry pages already cover the main lines of understanding, use, maintenance, expansion, and troubleshooting. The most valuable next splits are device-specific subpages, protocol-specific boundary pages, and a more detailed record of third-party dependencies and map data sources.
