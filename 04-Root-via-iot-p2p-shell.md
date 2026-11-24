# 4. Root via `iot/p2p/shell`

Now you become the broker and send the robot a `shell` command that starts a key-only root SSH server.
Reference: `docs/SSH-ROOT.md`.

## Step 1 — put your details into the scripts

- In `src/local-cloud/local_broker.py`, set `DID` to your robot's device id.
- In `src/local-cloud/payload_sshd.sh` (and later `persistence/start_sshd.sh`), replace the
  `ssh-ed25519 AAAA_REPLACE_WITH_YOUR_OWN_PUBLIC_KEY local-access` line with **your** public key
  (`t20_access.pub` from Prerequisites).
- Ensure `mirror.crt` / `mirror.key` are present (same cert as the MITM).

## Step 2 — run the fake broker

Stop the MITM (it was holding :443) and start the broker with the SSH payload:

```bash
sudo python3 src/local-cloud/local_broker.py src/local-cloud/payload_sshd.sh
```

The broker answers the robot's `CONNECT`/`SUBSCRIBE`, then publishes an `iot/p2p/shell` whose script is
`payload_sshd.sh`. The DNS rewrite from page 2 is what makes the robot connect here. If the robot is
already connected, bounce it (power-cycle, or wait for a reconnect) so it re-subscribes and runs the
payload. Watch `broker.log` for `>>> INVIATO comando shell (root)`.

## What the payload does (as root)

OpenSSH 7.9p1 ships on the robot but is crippled by three build bugs. `payload_sshd.sh` fixes all three
**without touching the read-only root filesystem** — only `/data` and the tmpfs-backed `/etc/passwd`:

1. **privsep path** is compiled to a nonexistent `/home/release/.../root` → copy `sshd` to `/data/ssh`
   and binary-patch the string to `/data/ssh/empty`.
2. **missing `sshd` user** → append one to `/etc/passwd` (a symlink to writable tmpfs).
3. **seccomp sandbox built for 32-bit ARM on an aarch64 process** → every syscall mismatches and the
   pre-auth child is SIGSYS-killed. Binary-patch the two `SECCOMP_RET_KILL` returns to `RET_ALLOW`.

Then it installs your key, writes a key-only `sshd_config`, and starts sshd on `:22`.

> ⚠️ The seccomp byte offsets are **specific to this firmware's `sshd` build**. On a different build,
> find the BPF program (anchor on the `AUDIT_ARCH_*` constants) and patch the equivalent returns. The
> method generalises; the exact bytes don't. See `docs/SSH-ROOT.md`.

## Step 3 — log in as root

```bash
ssh -i t20_access -o IdentitiesOnly=yes root@<ROBOT_IP>
id      # uid=0(root)
```

`IdentitiesOnly=yes` avoids your agent offering the wrong key first. For file copies use `scp -O` (the
robot's sshd has no sftp subsystem).

> If the handshake dies right after the banner, the seccomp patch didn't take (wrong offsets for your
> build) — see [FAQ & Troubleshooting](09-FAQ-and-Troubleshooting).

**Checkpoint:** `ssh root@<ROBOT_IP>` gives you a root shell. Right now it depends on the broker; the
next page makes it survive reboots on its own.

→ Next: **[Boot Persistence](05-Boot-Persistence)**
