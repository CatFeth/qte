# Quanteq

**RemnaNode VPS Deployment & Management CLI** for Debian/Ubuntu servers.

Automates the full lifecycle of a [Remnawave Node](https://docs.rw/) VPS — Docker & Compose v2, lockout-safe UFW firewall with outgoing ICMP rate-limiting, RAM-aware BBR/FQ/conntrack network tuning, native [Cloudflare WARP](https://github.com/distillium/warp-native), RemnaNode container management, self-updates, and post-update system config migrations.

---

## Quick Start

### Interactive Install / Menu
```bash
bash <(curl -fsSL https://qte.catfeth.link)
```
> Non-root users can run: `curl -fsSL https://qte.catfeth.link | sudo bash`

On first run, `quanteq` installs itself globally to `/usr/local/bin/quanteq` so you can manage the node anytime by running `quanteq`.

### Common Deployment Examples

```bash
# Automated install (pass Panel IP directly, IPv4 or IPv6)
bash <(curl -fsSL https://qte.catfeth.link) -p <PANEL_IP>

# Fast re-apply on production VPS (skip apt-get upgrade & log attach)
bash <(curl -fsSL https://qte.catfeth.link) -p <PANEL_IP> --skip-upgrade --no-logs

# Install without Cloudflare WARP
bash <(curl -fsSL https://qte.catfeth.link) -p <PANEL_IP> --skip-warp

# Keep 443/udp open (for QUIC / Hysteria2)
bash <(curl -fsSL https://qte.catfeth.link) -p <PANEL_IP> --keep-udp-443

# Fully non-interactive deploy with a prepared docker-compose.yml
bash <(curl -fsSL https://qte.catfeth.link) setup \
  -p <PANEL_IP> \
  --node-port 2222 \
  --compose-file ./docker-compose.yml \
  --skip-upgrade \
  --no-logs
```

---

## What Full Setup Configures (5 Steps)

1. **System Packages & Docker**
   - Updates APT index, optionally upgrades installed packages, and installs core utilities (`ca-certificates`, `curl`, `gnupg`, `ufw`, `iproute2`, `procps`, `nano`, `htop`, `cron`).
   - Installs Docker Engine & Docker Compose v2 plugin (cleanly handles pre-installed distro `docker.io`).
   - Configures safe `json-file` Docker log rotation (`10m × 3` in `/etc/docker/daemon.json`) if no `daemon.json` exists yet, without disrupting running containers.

2. **Firewall (UFW) & ICMP Rate-Limiting**
   - Auto-detects **all** active SSH ports (`SSH_CONNECTION`, Ubuntu 24.04 `ssh.socket`, live listening `sshd`/`sshd-session` sockets, `sshd -T`, and `sshd_config.d/*`) before enabling UFW to prevent SSH lockout.
   - Sets default `deny incoming` / `allow outgoing`, allows SSH, `80/tcp`, `443/tcp`, and restricts the RemnaNode port (default `2222/tcp`) strictly to the Panel IP (IPv4 or IPv6).
   - Removes `443/udp` allow rules by default for Reality stealth (configurable via `--keep-udp-443` or Menu → `3` → `3`).
   - Adds outgoing ICMP `destination-unreachable` rate-limiting (`5/s`, burst `10`) placed **before** conntrack `RELATED,ESTABLISHED` in `/etc/ufw/before.rules` (exempting IPv4 `fragmentation-needed` so PMTU Discovery stays intact) and `/etc/ufw/before6.rules`, with automatic rollback-and-retry if the kernel lacks `xt_limit`.
   - Sets loose `rp_filter=2` in `/etc/ufw/sysctl.conf` so `ufw enable`/`reload` never breaks Cloudflare WARP (`Table = off`), and enables `ufw.service` on boot.

3. **Network Tuning (BBR, FQ, Sysctl, Conntrack & Limits)**
   - Writes RAM-tiered socket buffers and `nf_conntrack` sizing (`≤1 GB`, `≤4 GB`, `>4 GB`) to `/etc/sysctl.d/99-zz-quanteq-network.conf`.
   - Enables TCP **BBR** + **FQ** qdisc (including multi-queue `mq` leaf tuning), loose `rp_filter=2`, conntrack hashsize tuning, `fs.file-max`, PAM `nofile` (`1048576`), and systemd `DefaultLimitNOFILE=1024:1048576`.
   - Persists tuning across reboots via `network-tune-persist.service` (`After=network-online.target ufw.service`).

4. **Cloudflare WARP ([distillium/warp-native](https://github.com/distillium/warp-native))**
   - Installs native WireGuard WARP interface (`warp`) with `Table = off`, fail-closed nftables kill-switch (`mark 51888`), and watchdog cron.
   - Supports optional WARP+ license key, status & exit-IP diagnostics, clean interface restart, and full uninstall via the WARP menu.

5. **RemnaNode ([docs.rw](https://docs.rw/))**
   - Creates `/opt/remnanode/docker-compose.yml` (`chmod 600`) via a staging editor (`nano -w` with `.yml` syntax highlighting so long `SECRET_KEY` lines never wrap) or `--compose-file`.
   - Validates YAML via `docker compose config`, checks port sync with UFW and `network_mode: host` safety, pulls the image, starts the container, and attaches logs.

---

## CLI Usage

```text
quanteq                      Open interactive menu
quanteq setup [OPTIONS]      Run full node deployment
quanteq status               Show system, UFW, BBR, WARP, RemnaNode & Config Sync status
quanteq logs                 Attach to RemnaNode container logs
quanteq xlogs                Show Xray Core logs (docker exec xlogs)
quanteq update [-y]          Update quanteq and check for pending system config migrations
quanteq migrate [-y]         Review & apply pending system config updates
quanteq remove               Uninstall quanteq CLI (keeps RemnaNode, UFW, BBR & WARP)
```

### Options

| Flag | Description |
|---|---|
| `-p, --panel-ip IP` | Set Remnawave Panel IP (IPv4 or IPv6) |
| `--node-port PORT` | Set RemnaNode service port (default: `2222`) |
| `--compose-file PATH` | Copy and validate `docker-compose.yml` from `PATH` (non-interactive) |
| `--skip-upgrade` | Skip `apt-get upgrade` |
| `--skip-warp` | Skip Cloudflare WARP installation |
| `--keep-udp-443` | Do not remove `443/udp` allow rule from UFW (QUIC / Hysteria2) |
| `--no-logs` | Do not attach to container logs after startup |
| `-y, --yes` | Auto-confirm prompts for `migrate` / `update` |
| `-v, --version` | Print installed version |
| `-h, --help` | Show help message |

---

## Interactive Menu

Running `quanteq` opens a live status dashboard with:

1. **Full Node Setup** — Packages, Docker, UFW, BBR/Sysctl, WARP, RemnaNode
2. **RemnaNode Management** — Edit `docker-compose.yml` & recreate, restart, update image, stop, container logs, Xray `xlogs`
3. **Firewall (UFW), Panel IP & Ports** — Change Panel IP (zero-downtime), change Node Port, toggle `443/udp`, re-apply UFW/ICMP, verbose status
4. **Network Tuning** — Re-apply BBR, FQ, sysctl, conntrack & FD limits
5. **Cloudflare WARP** — Install/reinstall (with optional WARP+ key), status/kill-switch/exit-IP check, clean restart, uninstall
6. **System Packages & Docker** — Update base packages, Docker Engine & Compose v2
7. **System & Node Status** — Full diagnostics (including `rp_filter`, conntrack, NTP, and Config Sync status)
8. **View Script Logs** — Last 50 lines of `/opt/quanteq/logs/quanteq.log`
9. **Update Script** — Self-update with syntax/signature checks and downgrade protection
10. **Sync System Configs** — Detect and apply pending system config migrations (live pending badge)
11. **Uninstall Script** — Remove `quanteq` CLI without touching node services

---

## Updating & Post-Update Migrations

```bash
quanteq update
```

`quanteq update` verifies the downloaded script (shebang, LF endings, signature, `bash -n`) and updates `/opt/quanteq/quanteq` atomically.

Immediately after updating (both via CLI `quanteq update` and Main Menu → `9`), `quanteq` automatically inspects the server for outdated system configurations — such as legacy `v2.0.x` ICMP/sysctl blocks, strict `rp_filter=1` in `/etc/ufw/sysctl.conf`, outdated `network-tune-persist.service`, disabled `ufw.service`, or missing Docker log rotation — shows the exact list of changes, and offers to apply them right away without restarting running RemnaNode containers.

You can also run this check anytime with:
```bash
quanteq migrate        # interactive review & apply
quanteq migrate --yes  # non-interactive apply
```

---

## Managed Paths

| Path | Purpose |
|---|---|
| `/opt/quanteq/quanteq`, `/usr/local/bin/quanteq` | Installed CLI script & global symlink |
| `/opt/quanteq/config.env` | Persistent settings (`PANEL_IP`, `REMNANODE_PORT`, `SSH_PORT`, `CLOSE_UDP_443`, `LAST_SEEN_VERSION`) |
| `/opt/quanteq/logs/quanteq.log` | Action & command logs (auto-rotated at 5 MB) |
| `/opt/remnanode/docker-compose.yml` | RemnaNode Compose configuration (`mode 600`) |
| `/etc/sysctl.d/99-zz-quanteq-network.conf` | BBR, FQ, socket buffers, conntrack, loose `rp_filter=2`, ICMP fallback |
| `/etc/systemd/system/network-tune-persist.service` | Boot persistence for modules, conntrack hashsize, sysctl & NIC qdisc |
| `/etc/security/limits.d/99-quanteq-nofile.conf` | PAM file descriptor limits (`1048576`) |
| `/etc/systemd/system.conf.d/99-quanteq-limits.conf` | Systemd `DefaultLimitNOFILE=1024:1048576` |
| `/etc/ufw/before.rules`, `/etc/ufw/before6.rules`, `/etc/ufw/sysctl.conf` | Outgoing ICMP rate-limit rules & loose `rp_filter=2` |
| `/etc/docker/daemon.json` | Default Docker `json-file` log rotation (`10m × 3`, created only if absent) |

---

## Requirements & References

- **OS:** Debian 11+ / Ubuntu 20.04+ (Debian-based Linux with `bash`, `systemd` recommended)
- **Remnawave Documentation:** [https://docs.rw/](https://docs.rw/)
- **Cloudflare WARP Native Installer:** [https://github.com/distillium/warp-native](https://github.com/distillium/warp-native)
