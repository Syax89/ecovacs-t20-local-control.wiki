# 5. Boot persistence (no flash, reversible)

Make root (and later the agent/bridge) come back on every boot — without flashing, and removable by
deleting one file. Reference: `docs/SSH-ROOT.md`.

## Why it works

At boot, ROS (`roscore`/`rosmaster`) starts Python **as root with `HOME=/data`** and Python's *user
site* enabled. Python therefore auto-imports a module named `usercustomize` from
`/data/.local/lib/python2.7/site-packages/`. Drop your hook there and it runs on every boot — **before**
`medusa` — with no changes to the read-only rootfs (`autostart.sh` is disabled there).

## Step 1 — install the SSH reinstaller

Copy `src/local-cloud/persistence/start_sshd.sh` to `/data/ssh/start_sshd.sh` (with your public key
inside it). It's idempotent: it exits immediately if `:22` is already listening, otherwise it re-applies
the patches and starts sshd.

```bash
scp -O -i t20_access src/local-cloud/persistence/start_sshd.sh root@<ROBOT_IP>:/data/ssh/start_sshd.sh
```

## Step 2 — install the boot hook

Copy `src/local-cloud/persistence/usercustomize.py` to
`/data/.local/lib/python2.7/site-packages/usercustomize.py`:

```bash
ssh -i t20_access root@<ROBOT_IP> 'mkdir -p /data/.local/lib/python2.7/site-packages'
scp -O -i t20_access src/local-cloud/persistence/usercustomize.py \
    root@<ROBOT_IP>:/data/.local/lib/python2.7/site-packages/usercustomize.py
```

The hook launches (detached, so it never blocks ROS) each installer **if present**, guarded by a
one-shot `/tmp` flag so it runs once per boot. It never raises. It wires up, when present:

```
/data/ssh/start_sshd.sh              (SSH)
/data/mdsbroker/mdsbroker_start.sh   (command bridge — page 6)
/data/mdsbroker/watchdog_start.sh    (watchdog — page 6)
/data/t20_mqtt_start.sh              (HA agent — page 6)
/data/privacy_start.sh               (privacy block — page 8)
```

## Step 3 — verify with a real reboot

With the fake broker **off**, reboot the robot and confirm sshd comes back on its own:

```bash
ssh -i t20_access root@<ROBOT_IP> reboot
# wait ~1–2 min
ssh -i t20_access -o IdentitiesOnly=yes root@<ROBOT_IP> 'id; uptime'
```

If you get a root shell, persistence works — **the fake broker and DNS rewrite are no longer needed for
SSH**.

## Removing persistence / cautions

- **Remove:** delete `usercustomize.py` (and optionally `/data/ssh/`). Nothing else was touched.
- ⚠️ **Factory reset wipes all of `/data`** — you lose root, hooks, agent, Wi-Fi config. Recovery =
  re-pair with the app + repeat the break-in. Don't factory reset.
- ⚠️ Do **not** print or copy `/data/config/netmon/serv.conf` — it's base64-encoded JSON that contains
  your Wi-Fi password in clear.

**Checkpoint:** root SSH survives a reboot by itself.

→ Next: **[Home Assistant Bridge](06-Home-Assistant-Bridge)**
