# 7. Map in Home Assistant

Render the robot's map locally as a Home Assistant **camera** entity — floor/walls, robot/charger, and
the cleaning path. Reference: `docs/MAP-RENDERING.md`. Files in `src/map-renderer/`.

## How it flows

```
robot agent ──▶ t20/<did8>/map/raw  (JSON: fragments + path + positions, retained)
                         │  t20_map_render.py on <HA_HOST>
                         └─▶ t20/<did8>/map  (PNG) ──▶ HA camera (MQTT discovery)
```

The agent already publishes `map/raw` (the bridge accumulates the minor-map fragments by index). You just
need to run the renderer on an always-on host — ideally the HA host.

## Install (pick one)

**Docker** — edit `host/user/pass/did` in `docker-compose.yml`, then:

```bash
cd src/map-renderer
docker compose up -d --build
```

**systemd** — edit the `ExecStart` line in `t20-map-render.service` (host/user/pass/did), then:

```bash
cd src/map-renderer
sudo ./install.sh          # creates a venv in /opt/t20-map and enables the service
journalctl -u t20-map-render -f
```

**One-shot test (no MQTT)** — decode a saved `map/raw` JSON to a PNG:

```bash
python3 t20_map_render.py --oneshot map_raw.json --out map.png
```

## Verify

A **Mappa** camera entity appears in Home Assistant and updates as the robot cleans (the agent
republishes `map/raw` periodically, default every ~5 min, and immediately on changes). Floor is light,
walls dark; green line = path; dots = robot (red) and charger (green).

## Notes

- The decode is byte-identical to deebot-client's; pieces are laid out **x-major** with **y pointing
  up**. If your map looks transposed/mirrored, re-check that layout (details in `docs/MAP-RENDERING.md`).
- There is **no live video** on the T20 — the cameras are grayscale obstacle sensors only. This is a map
  render, not a camera feed.

**Checkpoint:** the live map shows in Home Assistant, fully local.

→ Next: **[Privacy Mitigations](08-Privacy-Mitigations)**
