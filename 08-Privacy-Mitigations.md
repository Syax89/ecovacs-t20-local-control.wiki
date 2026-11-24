# 8. Privacy mitigations

Stop the out-of-context data the robot sends to Ecovacs, without breaking control or the app. Both
mitigations below are **reversible** and **zero-risk** for the robot. Full audit: `docs/PRIVACY.md`.

## What's being sent (recap)

- **🔴 Wi-Fi geolocation** — `onFwBuryPoint-bd_online/bd_offline` leak your **SSID** and **router BSSID**
  (the BSSID resolves to a physical location).
- **🟠 Floor plan + furniture, 🟠 interior AI photos, 🟠 wake-word audio, 🟡 logs** — bulk-uploaded over
  HTTPS to `iotin.ecouser.net` / `iotin-ww.ecouser.net` → `/data_collect/upload/generalData`.

## Why it's safe to cut

Once you control the robot from Home Assistant (reachable from outside your LAN via HA's own remote
access), the Ecovacs cloud is no longer needed for remote control — so cutting the exfil costs you
nothing operationally.

## Mitigation 1 — block the bulk-upload hosts

Kills maps/furniture/AI-images/wake-audio/log upload in one move, **without touching MQTT control or the
app**.

**Option A — on the robot** (persistent, self-contained): deploy
`src/local-cloud/persistence/privacy_start.sh` to `/data/privacy_start.sh`, enable it, and let the boot
hook re-apply it each boot (since `/etc/hosts` is tmpfs):

```bash
scp -O -i t20_access src/local-cloud/persistence/privacy_start.sh root@<ROBOT_IP>:/data/privacy_start.sh
ssh -i t20_access root@<ROBOT_IP> 'touch /data/privacy_hosts.on; sh /data/privacy_start.sh'
# adds: 0.0.0.0 iotin.ecouser.net   and   0.0.0.0 iotin-ww.ecouser.net
```

**Option B — at your DNS** (even simpler, no robot change): sink `iotin.ecouser.net` and
`iotin-ww.ecouser.net` in AdGuard/Pi-hole.

Reverse: `rm /data/privacy_hosts.on` and remove the two lines from `/etc/hosts` (or unblock in DNS).

## Mitigation 2 — drop the analytics (SSID/BSSID) packets

The bridge can **refuse to forward** the geolocation analytics while still forwarding everything else.
Enable it with a flag (the bridge from page 6 must be running):

```bash
ssh -i t20_access root@<ROBOT_IP> 'touch /data/mdsbroker/NO_ANALYTICS'
```

Now any PUBLISH whose topic contains `BuryPoint` (e.g. `onFwBuryPoint-bd_online`) is dropped before the
cloud; control and functional telemetry are untouched and `medusa` doesn't flap. Reverse: remove the
flag.

## Optional — full cloud kill-switch

If you want to cut the cloud entirely (you lose the app and OTA): `rm /data/mdsbroker/ENABLED`, remove
the `jmq…` redirect line from `/etc/hosts`, reboot. Not needed operationally since control + map are
already 100% local.

## Verify

- With the MITM briefly back on, confirm there are no more `data_collect` uploads and no `bd_online` /
  `bd_offline` reaching the cloud.
- Control from HA and the phone app still work; the robot still cleans.

**Checkpoint:** the out-of-context uploads are stopped, reversibly, with control intact. 🎉 You now have
a fully locally-controlled T20.

→ See **[FAQ & Troubleshooting](09-FAQ-and-Troubleshooting)** and the **[Glossary](10-Glossary)**.
