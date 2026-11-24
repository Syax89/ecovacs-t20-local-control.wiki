# 2. DNS redirect & transparent MITM

Goal: make the robot connect to **your** machine instead of the Ecovacs broker, read its traffic in
clear text, while the robot keeps working normally (you bridge it to the real cloud).

This works because of the key weakness: **the robot does not validate the broker's TLS certificate.**

## Step 1 — redirect the robot's cloud domains to your box

In your DNS server (AdGuard Home / Pi-hole / router), add A-record rewrites **for the robot only**,
pointing the Ecovacs endpoints at `<PROXY_HOST>`:

```
jmq-ngiot-<cc>.area.ww.ecouser.net   →   <PROXY_HOST>
api-rapp.cn.ecouser.net              →   <PROXY_HOST>
```

(Replace `<cc>` with your region, e.g. `it`. You'll confirm the exact name in the capture.)

> **Keep it narrow.** Rewrite only these robot-specific names, and ideally only for the robot's IP. The
> phone app and Home Assistant **do** validate certificates — if you hijack the domains they use, they
> break. The robot is the only client that accepts your cert.

Make sure the robot actually uses this DNS server (DHCP, or your router's upstream). Verify from the box:

```bash
dig +short jmq-ngiot-<cc>.area.ww.ecouser.net @<your_dns>   # should return <PROXY_HOST>
```

## Step 2 — run the transparent MITM

Edit the top of `src/local-cloud/mitm_proxy.py` and set `MY_IP` to `<PROXY_HOST>` (it uses this to avoid
forwarding to itself). Make sure `mirror.crt` / `mirror.key` exist (see Prerequisites). Then:

```bash
sudo python3 src/local-cloud/mitm_proxy.py
```

What it does:

- listens on TLS **:443** (and :8883/:5223) with your certificate — the robot connects and accepts it;
- reads the **SNI** (or assumes the broker if none), then re-resolves the **real** Ecovacs IP via
  **DNS-over-HTTPS to 1.1.1.1** (bypassing your own rewrite);
- opens TLS to the real cloud and **bridges** the two directions, logging every MQTT packet (topics +
  payloads) to `mitm.log` / `mqtt_full.log`.

The robot reconnects within ~90 s (or power-cycle it). You'll see `CONNECT`, `SUBSCRIBE`, and a stream of
`PUBLISH` lines.

## Step 3 — read off the essentials

From the capture, record:

- the exact **broker domain** and your **region code**;
- the **`<DID>`** (clientID is `<DID>@<class>/<resource>`), the **`<SERIAL>`** (CONNECT username),
  the **class** (`p1jij8`) and **resource**;
- the topic patterns the robot **subscribes** to, and the `iot/atr/*` telemetry it publishes.

Trigger some activity in the phone app (start/stop, open the map) to see the matching `iot/p2p/*`
commands flow by.

> **Privacy note:** the capture contains your SSID, router BSSID, serial, maps, etc. Treat `mitm.log` /
> `mqtt_full.log` as **sensitive** — never commit or share them. They are git-ignored in this project.

**Checkpoint:** the robot is online *through* your box, you can read its protocol in clear text, and you
have its identifiers.

→ Next: **[The Protocol](03-The-Protocol)**
