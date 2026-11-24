# 9. FAQ & Troubleshooting

## Is this legal / safe?

On **your own** device and network, for interoperability and auditing, this is legitimate in most
jurisdictions. It uses **no flashing** and **no UART**, touches only the writable `/data`, and is
reversible. Don't do it to devices you don't own. See `DISCLAIMER.md`.

## Will it brick my robot?

The chosen path is specifically designed to avoid that: the read-only root filesystem is never modified.
The one thing that *does* lose everything is a **factory reset** (it wipes `/data`). Don't do that.

## Does this work on firmware 1.27.0 / newer?

Unknown/likely-not for the `iot/p2p/shell` root path — a newer firmware may close it. This project was
done on **1.24.0** and deliberately **stays** there (updating risks closing the door and gains nothing
for local control/privacy; see `docs/FIRMWARE.md`). A unit that won't auto-update is usually held back by
Ecovacs's staged rollout, not by anything local.

## SSH connects then drops right after the banner

That's the **seccomp** sandbox killing the pre-auth child. Your firmware's `sshd` build has the BPF
returns at **different offsets** than the ones in `payload_sshd.sh`. Copy `/usr/sbin/sshd` off the robot
(`scp -O`), locate the BPF program (anchor on the `AUDIT_ARCH_ARM` = `0x40000028` and
`AUDIT_ARCH_AARCH64` = `0xc00000b7` constants), and patch the `SECCOMP_RET_KILL` (`0x00000000`) returns
to `SECCOMP_RET_ALLOW` (`0x7fff0000`). Details: `docs/SSH-ROOT.md`.

## The robot won't connect to my broker

- Confirm the DNS rewrite actually applies to the robot: `dig +short <broker> @<your_dns>` → `<PROXY_HOST>`.
- The robot caches connections; power-cycle it to force a reconnect.
- Make sure nothing else is on :443 of `<PROXY_HOST>` and you ran the script with `sudo`.
- Check your firewall allows `<ROBOT_IP> → <PROXY_HOST>:443`.

## After deploying, the daemons didn't start (but no error)

The **`pgrep` self-match trap**: your SSH command contained a `.py` filename, which matched your own
shell, so the start scripts thought the daemon was already up. Re-run launching only the `.sh` scripts,
and check in a **separate** SSH session. See `docs/HOME-ASSISTANT.md`.

## `scp` fails with a subsystem error

The robot's sshd has **no sftp subsystem** — use `scp -O` (legacy protocol).

## `ssh` offers the wrong key

Use `-o IdentitiesOnly=yes` so your agent doesn't try other keys first.

## Home Assistant shows stale values / "unavailable"

The agent publishes an LWT, so "unavailable" means the agent/robot is down — check the agent is running
(clean SSH session: look for the `t20_ha_mqtt.py` process) and that `<ROBOT_IP> → <HA_HOST>:1883` is
allowed.

## The map looks wrong (transposed/empty)

Pieces are **x-major** with **y up**; a naïve row-major read misplaces ~1/3 of the path. Keep the layout
from `t20_map_render.py` / `docs/MAP-RENDERING.md`. An empty map means no fragments arrived yet — run a
clean so the robot emits the map, and confirm `map/raw` is being published.

## Can I get a live camera feed / patrol video?

No. The T20's cameras are **grayscale obstacle sensors** (SC031GS) with no `/dev/video*` and no streaming
server — there is no live-video feature on this model. Obstacle avoidance works locally; interior photos
only exist as the AI obstacle-snapshot pipeline (which this project's privacy step blocks from uploading).

## How do I undo everything?

- Remove persistence: delete `/data/.local/lib/python2.7/site-packages/usercustomize.py`.
- Cloud kill-switch off: `rm /data/mdsbroker/ENABLED`, remove the `jmq…`/`iotin` lines from `/etc/hosts`,
  reboot.
- Remove privacy flags: `rm /data/privacy_hosts.on /data/mdsbroker/NO_ANALYTICS`.
- Remove the DNS rewrites. The robot returns to stock behaviour.
