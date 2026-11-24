# Ecovacs Deebot T20 Omni — Local Control & Privacy Audit (Wiki)

Welcome. This wiki is the **step-by-step manual** to reproduce the project from scratch on **your own**
Deebot T20 Omni: redirect its cloud traffic, learn the protocol, get root, make it persistent, control
everything from Home Assistant, render the map locally, and cut the data it sends to the manufacturer.

> ⚠️ **Only on hardware you own.** This is interoperability and security-research work on your own
> device, network and account. See the repository's `DISCLAIMER.md`.

## How this wiki is organised

The pages are meant to be followed **in order**. Each one ends with a "you should now have…" checkpoint.

1. **[Prerequisites](01-Prerequisites)** — hardware, software, network, and the identifiers you'll need.
2. **[DNS Redirect & MITM](02-DNS-Redirect-and-MITM)** — point the robot at your machine and read its
   traffic in clear text.
3. **[The Protocol](03-The-Protocol)** — what you're looking at: Ecovacs MQTT, telemetry and commands.
4. **[Root via `iot/p2p/shell`](04-Root-via-iot-p2p-shell)** — the discovery, and a working sshd.
5. **[Boot Persistence](05-Boot-Persistence)** — survive reboots without flashing.
6. **[Home Assistant Bridge](06-Home-Assistant-Bridge)** — ~60 entities, cloud intact.
7. **[Map in Home Assistant](07-Map-in-Home-Assistant)** — render the map as a camera.
8. **[Privacy Mitigations](08-Privacy-Mitigations)** — stop the out-of-context exfil.
9. **[FAQ & Troubleshooting](09-FAQ-and-Troubleshooting)**
10. **[Glossary](10-Glossary)**

## The big picture

```
Phase 1 (break in, temporary):   robot ──DNS rewrite──▶ your box (MITM then fake broker) ──▶ root shell
Phase 2 (steady state):          robot runs agent+bridge ──▶ Home Assistant ;  cloud kept intact
```

## What you end up with

- Key-only **root SSH** on the robot, persistent across reboots, reversible, no flash, no UART.
- **Home Assistant** control with app parity + a **locally rendered map**.
- The Ecovacs **cloud still working** (app, OTA) — or cut entirely with a documented kill-switch.
- **Two reversible privacy mitigations** that stop the Wi-Fi-geolocation, floor-plan, photo and
  wake-word-audio uploads.

## Reference (deeper, in the repo)

The `docs/` folder holds the reference material behind each step:
`ARCHITECTURE.md`, `PROTOCOL.md`, `SSH-ROOT.md`, `HOME-ASSISTANT.md`, `MAP-RENDERING.md`, `PRIVACY.md`,
`HARDWARE.md`, `FIRMWARE.md`.

## Credits

Built on public prior art: **deebot-client**, **dontvacuum.me** (Dennis Giese),
**CVE-2024-52331** / **denysvitali/ecovacs-firmware-tools**.
