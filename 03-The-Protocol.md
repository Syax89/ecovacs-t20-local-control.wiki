# 3. The protocol

A quick orientation so the next steps make sense. Full reference: `docs/PROTOCOL.md`.

## It's just Ecovacs MQTT

The robot speaks **MQTT over TLS :443** to `jmq-ngiot-<cc>.area.ww.ecouser.net`. The message schema is
the standard Ecovacs one that **deebot-client** already implements — so you can reuse that library's
command catalogue instead of inventing anything.

- **clientID** = `<DID>@<class>/<resource>`
- **username** = `<SERIAL>`

## Telemetry (robot → cloud)

Published on `iot/atr/on<Event>/<DID>/<class>/<resource>/j`, payload
`{"header":{…},"body":{"data":{…}}}`. Examples: `onBattery`, `onChargeState`, `onError`, `onWorkMode`,
`onSpeed`, `onStationState`, `onMajorMap`/`onMinorMap`/`onMapTrace`, `onSched_V2`, and the analytics
`onFwBuryPoint-*`.

## Commands (request/response)

The robot **subscribes** to `iot/p2p/+/+/+/+/<DID>/<class>/<resource>/+/+/+`.

- **request:** `iot/p2p/<CMD>/<sender>/ecosys/1234/<DID>/<class>/<resource>/q/<reqid>/j`
- **response:** `iot/p2p/<CMD>/<DID>/<class>/<resource>/<sender>/ecosys/1234/p/<reqid>/j`

`q` = request, `p` = response, `<reqid>` links them. Commands you'll use a lot: `clean`, `charge`,
`setSpeed`, `setWaterInfo`, `setWorkMode`, `setVolume`, `playSound`, plus `getXxx` for state. The full
table (incl. Omni station actions) is in `docs/PROTOCOL.md`.

## The one that matters for root: `iot/p2p/shell`

The cloud sends:

```
iot/p2p/shell/<sender>/ecosys/1234/<DID>/<class>/<resource>/q/<reqid>/j
{"script":"<base64 /bin/sh script>"}
```

…and the robot runs that script **as root**. Since you can be the broker, you can send this yourself.
That's the next page.

**Checkpoint:** you understand telemetry vs. commands, the `q`/`p` split, and that `shell` runs as root.

→ Next: **[Root via `iot/p2p/shell`](04-Root-via-iot-p2p-shell)**
