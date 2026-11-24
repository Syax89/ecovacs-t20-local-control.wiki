# 1. Prerequisites

## Hardware

- An **Ecovacs Deebot T20 Omni** (app class `p1jij8`, internal model `zj2231`) **that you own**, on the
  LAN you control. This project was done on firmware **1.24.0**; the `iot/p2p/shell` root path may be
  closed on much newer firmware (see [FIRMWARE](09-FAQ-and-Troubleshooting) notes). Don't update to find
  out.
- A small always-on computer on the robot's LAN for the break-in (a laptop works; a Pi/NAS is nicer for
  the map renderer later). Linux or macOS, with **Python 3** and **`openssl`**.
- A **Home Assistant** instance (any supported install) with the **Mosquitto broker** add-on, for local
  control and the map.

## Software you'll install/use

| Where | What |
|---|---|
| Your box | `python3`, `openssl`, `curl`, `dig`; the scripts in `src/local-cloud/`. |
| DNS | AdGuard Home, Pi-hole, or a router that can override single A records. |
| Home Assistant | Mosquitto broker add-on + MQTT integration. |
| HA host | `python3` + `paho-mqtt` + `Pillow` (for the map renderer). |

## Network preparation

- Note the robot's **IP** (`<ROBOT_IP>`) and your break-in box's **IP** (`<PROXY_HOST>`). If your robot
  is on a separate VLAN, you'll later need a firewall rule `<ROBOT_IP> → <HA_HOST>:1883`.
- You need to be able to **override DNS for the robot only**. The cleanest setup is a DNS server (AdGuard
  Home / Pi-hole) where you can add a per-name A-record rewrite, and make the robot use it (DHCP option,
  or the router's DNS).

## Identifiers you'll need (and how you'll get them)

You do **not** need these up front — you read them from the capture and from the device:

| Identifier | Where it comes from |
|---|---|
| `<DID>` (device id, a UUID) | from the MQTT `CONNECT` clientID in the capture, or `mdsctl` once you have root |
| `<SERIAL>` | the MQTT `CONNECT` username in the capture |
| broker domain `jmq-ngiot-<cc>.area.ww.ecouser.net` | seen in the capture; `<cc>` is your region |
| class / resource (`p1jij8` / e.g. `bIsv`) | from the clientID |

## Generate your TLS certificate

The robot does **not** validate the broker's certificate, so a self-signed one is enough. In
`src/local-cloud/`:

```bash
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout mirror.key -out mirror.crt -days 3650 \
  -subj "/CN=ecouser.net"
```

## Generate your SSH key

You'll authorise this key on the robot:

```bash
ssh-keygen -t ed25519 -f t20_access -N ""
# put the contents of t20_access.pub into payload_sshd.sh and persistence/start_sshd.sh
```

**Checkpoint:** you have a box on the robot's LAN with Python 3 + openssl, a DNS server you can
override for the robot, a Home Assistant + Mosquitto, a self-signed cert, and an SSH keypair.

→ Next: **[DNS Redirect & MITM](02-DNS-Redirect-and-MITM)**
