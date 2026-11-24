# 10. Glossary

| Term | Meaning |
|---|---|
| **medusa** | The robot's cloud client daemon; speaks MQTT/TLS to the Ecovacs broker. |
| **mdsctl** | On-robot control CLI talking to `medusa` over a JSON socket (`/tmp/mds_cmd.sock`). |
| **ROS / eros** | The robot's internal middleware (a customised ROS); starts the Python that loads our boot hook. |
| **`iot/atr/*`** | MQTT telemetry topics (robot → cloud): battery, state, map, errors, etc. |
| **`iot/p2p/*`** | MQTT command topics (request `q` / response `p`) between cloud and robot. |
| **`iot/p2p/shell`** | A command whose payload is a base64 `/bin/sh` script the robot runs **as root** — the root primitive. |
| **FwBuryPoint** | Ecovacs analytics events (`bd_online`, `bd_offline`, …) — carry SSID/BSSID geolocation data. |
| **data_collect / generalData** | The HTTPS bulk-upload endpoint (`iotin(-ww).ecouser.net`) for maps, furniture, photos, audio, logs. |
| **DID** | Device id (a UUID) identifying the robot to the cloud. |
| **class / resource** | The robot's app class (`p1jij8`) and a per-session resource id; part of the MQTT clientID. |
| **mid** | Map id; identifies a stored map. **mssid** = map sub-set id (a room). |
| **`/data`** | The robot's only writable partition (ext4). Everything we install lives here; survives reboot, wiped by factory reset. |
| **squashfs rootfs** | The read-only root filesystem; never modified by this project. |
| **privsep** | OpenSSH's privilege separation (unprivileged child + chroot). One of the three sshd blockers. |
| **seccomp-BPF** | A kernel syscall filter; OpenSSH installs one, but it's built for the wrong CPU arch here → kills sshd until patched. |
| **AUDIT_ARCH_ARM / _AARCH64** | `0x40000028` (32-bit) vs `0xc00000b7` (64-bit); the mismatch is the seccomp bug. |
| **MITM** | Man-in-the-middle; here a transparent TLS proxy that reads the robot↔cloud stream in clear text. |
| **NGIoT** | Ecovacs's newer local-P2P stack (CoAP/WebSocket/PSK). **Not** implemented on the T20 — hence the root-based approach. |
| **deebot-client** | Open-source implementation of the Ecovacs MQTT protocol; the command catalogue reference. |
| **mirror.crt / mirror.key** | Your self-signed TLS cert/key presented to the robot (which doesn't validate it). |
| **`<PROXY_HOST>` / `<ROBOT_IP>` / `<HA_HOST>`** | Your break-in box / the robot / the Home Assistant host. |

See the repository `docs/` for the full reference material.
