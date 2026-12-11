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
