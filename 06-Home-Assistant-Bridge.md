# 6. Home Assistant bridge

Now control the robot from Home Assistant's own Mosquitto, with app parity, while the Ecovacs cloud keeps
working. Reference: `docs/HOME-ASSISTANT.md`. All files are in `src/on-robot/`.

## The pieces

- **Agent** `t20_ha_mqtt.py` — runs on the robot; pure-socket MQTT 3.1.1 (no deps, no TLS) to HA's
  Mosquitto; publishes HA discovery + state, handles commands, polls for state, and sets an LWT.
- **Bridge** `mdsbroker.py` — transparent TLS bridge between `medusa` and the real cloud; lets you
  **inject** `iot/p2p/*` commands (start/stop/dock…) and **sniffs** telemetry into `telemetry.json`.
- **Watchdog** `mdsbroker_watchdog.py` — keeps the bridge alive; fail-safe removes the redirect so
  `medusa` is never isolated.

## Step 1 — prepare Home Assistant

- Install the **Mosquitto broker** add-on and the **MQTT** integration.
- Create an MQTT user for the robot.
- If the robot is on another VLAN, add a firewall rule `<ROBOT_IP> → <HA_HOST>:1883`.

## Step 2 — configure and deploy the agent

Create `/data/t20_mqtt.conf` on the robot from `t20_mqtt.conf.example`:

```ini
host=<HA_HOST>
port=1883
user=<mqtt_user>
pass=<mqtt_pass>
did=<DID>
name=Deebot T20 Omni
poll=10
ignore_errors=
```

Deploy the agent and its launcher:

```bash
scp -O -i t20_access src/on-robot/t20_ha_mqtt.py     root@<ROBOT_IP>:/data/t20_ha_mqtt.py
scp -O -i t20_access src/on-robot/t20_mqtt_start.sh  root@<ROBOT_IP>:/data/t20_mqtt_start.sh
```

## Step 3 — deploy the bridge + watchdog

```bash
ssh -i t20_access root@<ROBOT_IP> 'mkdir -p /data/mdsbroker'
scp -O -i t20_access src/on-robot/mdsbroker.py           root@<ROBOT_IP>:/data/mdsbroker/mdsbroker.py
scp -O -i t20_access src/on-robot/mdsbroker_watchdog.py  root@<ROBOT_IP>:/data/mdsbroker/mdsbroker_watchdog.py
scp -O -i t20_access src/on-robot/mdsbroker_start.sh     root@<ROBOT_IP>:/data/mdsbroker/mdsbroker_start.sh
scp -O -i t20_access src/on-robot/watchdog_start.sh      root@<ROBOT_IP>:/data/mdsbroker/watchdog_start.sh
# copy your cert/key for the bridge's local TLS side:
scp -O -i t20_access mirror.crt mirror.key               root@<ROBOT_IP>:/data/mdsbroker/
# set the CLOUD_IP for your region inside mdsbroker.py (discover it):
dig +short jmq-ngiot-<cc>.area.ww.ecouser.net
```

Enable the bridge (it's gated by a flag) and start everything **via the `.sh` scripts only**:

```bash
ssh -i t20_access root@<ROBOT_IP> 'touch /data/mdsbroker/ENABLED'
ssh -i t20_access root@<ROBOT_IP> 'sh /data/mdsbroker/mdsbroker_start.sh; \
  sh /data/mdsbroker/watchdog_start.sh; sh /data/t20_mqtt_start.sh'
```

> ⚠️ **The `pgrep` self-match trap.** Do **not** include the `.py` filenames in your SSH command — it
> matches your own shell, and the start scripts will wrongly think the daemons are already running.
> Launch only the `.sh` scripts, and check status in a **separate, clean** SSH session.

## Step 4 — verify in Home Assistant

- A device **Deebot T20 Omni** appears with ~60 entities (vacuum, selects, numbers, switches, buttons,
  sensors).
- Press **Start** / **Return to dock** and watch the robot respond; battery/state update.
- Per-room cleaning: publish room `mssid`s to `t20/<did8>/cmd`-sibling topic `t20/<did8>/room` (e.g.
  `2,3`); the "Rooms (mssid)" sensor lists them.

The bridge kill-switch at any time: `rm /data/mdsbroker/ENABLED`, remove the `jmq…` line from
`/etc/hosts`, reboot → `medusa` goes straight to the cloud, as if nothing was installed.

**Checkpoint:** you drive the robot from Home Assistant; the cloud/app still work in parallel.

→ Next: **[Map in Home Assistant](07-Map-in-Home-Assistant)**
