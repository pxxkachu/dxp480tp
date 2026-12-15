# Arch NAS (UGREEN DXP480T Plus)

Arch Linux install (`install.sh`) and post-install configuration for the UGREEN DXP480T Plus NAS.

---

## Installation — run from the git repo (Arch live ISO)

Run these steps on the **official Arch Linux live ISO** (UEFI boot, networking required). The script **wipes every disk you select** (OS disk plus data-array disks).

### Before you start

1. **BIOS:** UEFI mode (CSM/Legacy off). Disable Secure Boot if the live USB will not boot. On UGREEN boxes when not running UGOS, disable the hardware watchdog.
2. **Network:** Ethernet preferred — verify with `ping -c 3 archlinux.org`.
3. **Live session:** Open a root shell (you are root on tty1 by default).

### Clone the repo and run `install.sh`

Repo: [github.com/pxxkachu/dxp480t_arch](https://github.com/pxxkachu/dxp480t_arch)

```bash
pacman -Sy --needed git
git clone https://github.com/pxxkachu/dxp480t_arch.git /tmp/dxp480tp
cd /tmp/dxp480tp
bash install.sh
```

SSH clone (if you use GitHub SSH keys):

```bash
git clone git@github.com:pxxkachu/dxp480t_arch.git /tmp/dxp480tp
cd /tmp/dxp480tp
bash install.sh
```

### What the installer prompts for

| Prompt | Example |
|--------|---------|
| OS disk | Pick the NVMe/SATA boot drive by number |
| EFI partition size | `512M` or `1G` |
| Data array disks | At least 2 remaining disks, space-separated numbers |
| Hostname | `dxp480tp` |
| Username | `admin` |
| Timezone | `America/Chicago` |
| Locale | `en_US.UTF-8` |
| Data array label | `media` |
| Data array mount point | `/media` |
| Password | root, then your user |
| Confirmation | type `ERASE` to destroy the selected disks |

The installer creates an ext4 root on the OS disk, a Btrfs RAID0 data pool (RAID1 metadata) on the data disks, systemd-boot, NetworkManager, OpenSSH, monthly scrub and daily snapshot timers, and zram swap. When it finishes, remove the install medium and reboot. Then continue with **Post-install** below (on the installed system).

---

## Post-install

Steps below run **after** the first successful boot into the installed system.

**SSH from Ghostty (macOS):** if `sudo` fails with `ncurses: cannot initialize terminal type ($TERM="xterm-ghostty")` or `Error opening terminal: xterm-ghostty`, add to `~/.bashrc`:

```bash
[[ "$TERM" == xterm-ghostty ]] && export TERM=xterm-256color
```

Then `source ~/.bashrc`, or one-shot: `sudo TERM=xterm-256color pacman -S …`

## Pre-flight checks

Verify the Btrfs data pool and nested snapshots mount are both up, and that `fstab` lists them:

```bash
mountpoint /media
mountpoint /media/.snapshots
grep -E '[[:space:]]/media(/\.snapshots)?[[:space:]]' /etc/fstab
```

Both `mountpoint` commands should succeed. `fstab` should show two Btrfs lines (`subvol=@media` and `subvol=@snapshots`). If a mount is missing:

```bash
sudo mount -a
mountpoint /media
mountpoint /media/.snapshots
```

If `mount -a` fails, fix the `/media` entries in `/etc/fstab` (UUID + `subvol=@media` / `subvol=@snapshots`, options `noatime,compress=zstd:1,space_cache=v2`) before continuing. Temporary mount without fstab:

```bash
sudo mount -t btrfs -o noatime,compress=zstd:1,space_cache=v2,subvol=@media LABEL=media /media
sudo mkdir -p /media/.snapshots
sudo mount -t btrfs -o noatime,compress=zstd:1,space_cache=v2,subvol=@snapshots LABEL=media /media/.snapshots
```

## 1. Install and authenticate Tailscale

Admin / *arr / Vaultwarden / Caddy HTTPS reach this NAS over Tailscale. Caddy binds a **static** Tailscale IP after a wait-gate (step 15). **Exception:** Plex Media Server keeps **Remote Access** for direct streaming (not via Caddy).

```bash
sudo pacman -S --needed tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
tailscale ip -4
```

Confirm you can SSH over Tailscale (`ssh admin@<TS_IP>`) before locking down password auth in the next step. Do **not** port-forward *arr / qBit / Caddy / Vaultwarden — those stay Tailscale + HTTPS. Leave Plex Remote Access (and its usual `:32400` / UPnP or manual map) alone so apps can stream off-tailnet.

## 2. Harden SSH

Install a drop-in that prefers key auth and disables root password login. Keep a root console or verified Tailscale key session open until you confirm a new login works.

```bash
sudo mkdir -p /etc/ssh/sshd_config.d
sudo tee /etc/ssh/sshd_config.d/99-hardening.conf > /dev/null <<'EOF'
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
X11Forwarding no
AllowTcpForwarding no
EOF

sudo sshd -t
sudo systemctl reload sshd
```

Install your public key first if you have not already:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
# paste your key into ~/.ssh/authorized_keys, then:
chmod 600 ~/.ssh/authorized_keys
```


Optional brute-force protection:

```bash
sudo pacman -S --needed fail2ban
sudo systemctl enable --now fail2ban
```

## 3. Update /etc/hosts

```bash
sudo nano /etc/hosts

127.0.0.1   localhost
127.0.1.1   dxp480tp.localdomain dxp480tp

::1         localhost ip6-localhost ip6-loopback
fe00::0     ip6-localnet
ff00::0     ip6-mcastprefix
ff02::1     ip6-allnodes
ff02::2     ip6-allrouters

<Tailscale_IP>     <Tailscale_full_name> dxp480tp
```

## 4. Create media group and pre-create arr service accounts

Create the shared media group:

```bash
sudo groupadd media
```

Create sonarr, radarr, prowlarr, plex, qui, autobrr, and caddy accounts **before** installing their packages. The AUR and pacman packages ship sysusers files that auto-create these accounts with their own default groups. Pre-creating them with the correct home directory prevents that — sysusers skips users that already exist.

```bash
sudo useradd --system --no-create-home --home-dir /dev/null --shell /usr/bin/nologin --gid media sonarr
sudo useradd --system --no-create-home --home-dir /dev/null --shell /usr/bin/nologin --gid media radarr
sudo useradd --system --no-create-home --home-dir /dev/null --shell /usr/bin/nologin --gid media prowlarr
sudo useradd --system --no-create-home --home-dir /dev/null --shell /usr/bin/nologin --gid media plex
sudo useradd --system --home-dir /var/lib/qui --shell /usr/bin/nologin --gid media qui
sudo useradd --system --home-dir /var/lib/autobrr --shell /usr/bin/nologin --gid media autobrr
sudo useradd --system --home-dir /var/lib/caddy --shell /usr/bin/nologin caddy
sudo passwd --lock sonarr
sudo passwd --lock radarr
sudo passwd --lock prowlarr
sudo passwd --lock plex
sudo passwd --lock qui
sudo passwd --lock autobrr
sudo passwd --lock caddy
```

## 5. Install qBittorrent

```bash
sudo pacman -S qbittorrent-nox
```

The package creates user `qbt` and `/var/lib/qbittorrent` via sysusers/tmpfiles. Add it to the shared `media` group:

```bash
sudo usermod --gid media qbt
sudo passwd --lock qbt
```

## 6. Install paru (AUR helper)

`paru` is not available until you bootstrap it once. Build `paru-bin` from the AUR as your normal user (**do not use sudo** for `makepkg`):

```bash
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/paru-bin.git /tmp/paru-bin
cd /tmp/paru-bin
makepkg -si --noconfirm
cd ~
rm -rf /tmp/paru-bin
paru --version
```

## 7. Install Sonarr, Radarr, Prowlarr, autobrr, Qui, and Plex (AUR)

**Run as your normal user — do NOT use sudo:**

```bash
paru -S --needed sonarr-bin radarr-bin prowlarr-bin autobrr-bin qui plex-media-server
```

Fix group membership after install (AUR tmpfiles may reset permissions):

```bash
sudo usermod --gid media qui
sudo usermod --gid media autobrr
sudo usermod -aG media plex
```

## 8. Add admin user to media group

```bash
sudo usermod -aG media admin
```

Log out and back in after this step for the group membership to take effect.

## 9. Create service data directories

```bash
sudo mkdir -p /var/lib/qbittorrent
sudo chown qbt:media /var/lib/qbittorrent
sudo chmod 775 /var/lib/qbittorrent

sudo mkdir -p /var/lib/sonarr
sudo chown sonarr:media /var/lib/sonarr
sudo chmod 775 /var/lib/sonarr

sudo mkdir -p /var/lib/radarr
sudo chown radarr:media /var/lib/radarr
sudo chmod 775 /var/lib/radarr

sudo mkdir -p /var/lib/prowlarr
sudo chown prowlarr:media /var/lib/prowlarr
sudo chmod 775 /var/lib/prowlarr

sudo mkdir -p /var/lib/qui /var/lib/autobrr
sudo chown qui:media /var/lib/qui
sudo chown autobrr:media /var/lib/autobrr
sudo chmod 775 /var/lib/qui /var/lib/autobrr

sudo mkdir -p /var/lib/plex
sudo chown plex:plex /var/lib/plex
sudo chmod 755 /var/lib/plex

sudo mkdir -p /var/lib/caddy
sudo chown caddy:caddy /var/lib/caddy
sudo chmod 750 /var/lib/caddy
```

## 10. Create media directories

```bash
sudo mkdir -p /media/downloads/{pending,complete,torrents}
sudo mkdir -p /media/{movies,shows}

sudo chown qbt:media /media/downloads /media/downloads/pending /media/downloads/complete /media/downloads/torrents
sudo chown radarr:media /media/movies
sudo chown sonarr:media /media/shows

sudo chmod 2775 /media/downloads /media/downloads/pending /media/downloads/complete /media/downloads/torrents /media/movies /media/shows
```

The setgid bit (2775) ensures new files inherit the `media` group regardless of which service creates them.

## 11. Configure systemd services

All packages ship their own service files. Use drop-in overrides to set the group and umask without replacing the vendor units — package updates flow through automatically.

### qBittorrent

The package ships a template service (`qbittorrent-nox@.service`). The instance name is the user — `qbittorrent-nox@qbt` runs as user `qbt`. Override the instance to set our group and umask:

```bash
sudo mkdir -p /etc/systemd/system/qbittorrent-nox@qbt.service.d
sudo nano /etc/systemd/system/qbittorrent-nox@qbt.service.d/override.conf

[Service]
Group=media
UMask=002
```
### Sonarr
```bash
sudo mkdir -p /etc/systemd/system/sonarr.service.d
sudo nano /etc/systemd/system/sonarr.service.d/override.conf

[Service]
Group=media
UMask=002
```
### Radarr
```bash
sudo mkdir -p /etc/systemd/system/radarr.service.d
sudo nano /etc/systemd/system/radarr.service.d/override.conf

[Service]
Group=media
UMask=002
```
### Prowlarr
```bash
sudo mkdir -p /etc/systemd/system/prowlarr.service.d
sudo nano /etc/systemd/system/prowlarr.service.d/override.conf

[Service]
Group=media
UMask=002
```

### Qui

Generate the config file before starting the service:

```bash
sudo -u qui /usr/bin/qui generate-config --config-dir /var/lib/qui
ls -la /var/lib/qui/config.toml
```

The AUR package ships a default unit. Override it to set the data directory, listen on all interfaces for Tailscale access (change to `127.0.0.1` in step 15 for HTTPS-only), and run as the `qui` user with group `media`:

```bash
sudo mkdir -p /etc/systemd/system/qui.service.d
sudo nano /etc/systemd/system/qui.service.d/override.conf

[Service]
Group=media
UMask=002
Environment=QUI__HOST=0.0.0.0
ExecStart=
ExecStart=/usr/bin/qui serve --config-dir /var/lib/qui --data-dir /var/lib/qui
```

### autobrr

Pre-create the config so autobrr listens on all interfaces (needed for direct Tailscale access; change to `127.0.0.1` in step 15 for HTTPS-only). First generate a random session secret:

```bash
head /dev/urandom | tr -dc A-Za-z0-9 | head -c32; echo
```

Copy the output, then create the config:

```bash
sudo nano /var/lib/autobrr/config.toml

host = "0.0.0.0"
port = 7474
sessionSecret = "<paste your generated secret>"
```

```bash
sudo chown autobrr:media /var/lib/autobrr/config.toml
sudo chmod 640 /var/lib/autobrr/config.toml
```

Create the systemd service:

```bash
sudo nano /etc/systemd/system/autobrr.service

[Unit]
Description=autobrr service
After=network-online.target

[Service]
Type=simple
User=autobrr
Group=media
ExecStart=/usr/bin/autobrr --config=/var/lib/autobrr
Restart=on-failure
RestartSec=10
UMask=002

[Install]
WantedBy=multi-user.target
```

### Plex Media Server

```bash
sudo mkdir -p /etc/systemd/system/plexmediaserver.service.d
sudo nano /etc/systemd/system/plexmediaserver.service.d/override.conf

[Service]
Group=media
UMask=002
```

## 12. Start all services

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now qbittorrent-nox@qbt sonarr radarr prowlarr qui autobrr plexmediaserver
```

Verify they're running:

```bash
systemctl status qbittorrent-nox@qbt sonarr radarr prowlarr qui autobrr plexmediaserver
```

Get qBittorrent's initial admin password from its journal:

```bash
sudo journalctl -u qbittorrent-nox@qbt -n 20 | grep -i password
```

## 13. Access services

All services are accessible from any device on your Tailscale network using the Tailscale IP. After step 15, use the HTTPS URLs on `lehaus.io` / `lehaus.me` instead.

| Service      | URL                         |
|--------------|-----------------------------|
| Qui          | `http://<TS_IP>:7476`       |
| qBittorrent  | `http://<TS_IP>:8080`       |
| Sonarr       | `http://<TS_IP>:8989`       |
| Radarr       | `http://<TS_IP>:7878`       |
| Prowlarr     | `http://<TS_IP>:9696`       |
| Plex         | `http://<TS_IP>:32400/web`  |
| autobrr      | `http://<TS_IP>:7474`       |


## 14. Install Vaultwarden

Self-hosted Bitwarden-compatible password manager. Listens on localhost; HTTPS via Caddy in step 15 at `https://warden.lehaus.io` (and `https://warden.lehaus.me`). Caddy serves both hostnames; Vaultwarden’s `DOMAIN` must be **one** canonical URL (clients + WebAuthn/attachments). Keep `.io` until you cut over, then flip `DOMAIN` to `.me` and update Bitwarden apps.

```bash
sudo pacman -S vaultwarden vaultwarden-web
```

The package creates user `vaultwarden` and `/var/lib/vaultwarden`. Configure:

```bash
sudo nano /etc/vaultwarden.env
```

```
DOMAIN=https://warden.lehaus.io
ROCKET_ADDRESS=127.0.0.1
ROCKET_PORT=8000
WEB_VAULT_ENABLED=true
WEB_VAULT_FOLDER=/usr/share/webapps/vaultwarden-web
DATA_FOLDER=/var/lib/vaultwarden
WEBSOCKET_ENABLED=false
SIGNUPS_ALLOWED=true
```

```bash
sudo chown vaultwarden:vaultwarden /var/lib/vaultwarden
sudo chmod 700 /var/lib/vaultwarden
sudo passwd --lock vaultwarden
sudo systemctl enable --now vaultwarden
curl -sI http://127.0.0.1:8000 | head -1
```

Create your account at `http://127.0.0.1:8000` on the NAS (or `https://warden.lehaus.io` after step 15). Then disable registration:

```bash
sudo nano /etc/vaultwarden.env
# SIGNUPS_ALLOWED=false
sudo systemctl restart vaultwarden
```

In Bitwarden clients, set **Server URL** to whatever matches `DOMAIN` (today `https://warden.lehaus.io`).

Optional admin panel — run `sudo -u vaultwarden vaultwarden hash`, add `ADMIN_TOKEN=<PHC output>` to `/etc/vaultwarden.env`, restart, then open `https://warden.lehaus.io/admin` with the password you entered (not the PHC string).

Back up `/var/lib/vaultwarden` regularly (`db.sqlite3`, `rsa_key.pem`, `attachments/`). Use SQLite `.backup` while the service is running, or include the directory in btrfs snapshots (step 16).

## 14b. Mirror Vaultwarden → Bitwarden Cloud (US)

Nightly one-way sync with [martadams89/bitwarden-sync](https://github.com/martadams89/bitwarden-sync): export Vaultwarden, keep an encrypted local archive under `/data`, then **clear and re-import** the personal Bitwarden Cloud US vault. Organizations / multi-user are not synced. **Vaultwarden is the source of truth** — edits made only in Cloud are wiped on the next run.

Requires Caddy (step 15) so `https://warden.lehaus.io` is reachable from the NAS. Install this section after Vaultwarden works over HTTPS.

### Prerequisites

1. Free **Bitwarden Cloud US** account (`https://vault.bitwarden.com`). Email/password may differ from Vaultwarden.
2. Personal **API keys** on both vaults (web vault → Account Settings → Security → API Key): `client_id` + `client_secret`.
3. Destination Cloud vault contents must be disposable (full wipe + import every run).

### Packages and Bitwarden CLI wrappers

```bash
sudo pacman -S --needed nodejs npm openssl curl jq util-linux expect python
sudo npm install -g @bitwarden/cli@2025.12.0
sudo ln -sf "$(command -v bw)" /usr/local/bin/bw-old
sudo ln -sf "$(command -v bw)" /usr/local/bin/bw-new
bw-old --version
bw-new --version
```

Pin `2025.12.0` — newer 2026.x CLIs have broken Vaultwarden login and Cloud import (see upstream [#50](https://github.com/martadams89/bitwarden-sync/issues/50)).

### System user and directories

```bash
sudo useradd --system --home-dir /var/lib/bitwarden-sync --create-home \
  --shell /usr/bin/nologin bitwarden-sync
sudo passwd --lock bitwarden-sync

sudo mkdir -p /var/lib/bitwarden-sync/{secrets,state} \
  /usr/local/lib/bitwarden-sync \
  /data/bitwarden-sync/backups
sudo chown -R bitwarden-sync:bitwarden-sync /var/lib/bitwarden-sync /data/bitwarden-sync
sudo chmod 700 /var/lib/bitwarden-sync /var/lib/bitwarden-sync/secrets /var/lib/bitwarden-sync/state
sudo chmod 750 /data/bitwarden-sync /data/bitwarden-sync/backups
```

If `/data` is not mounted yet (step 16), create the backups dir after the data SSD is online, or temporarily use `/var/lib/bitwarden-sync/backups` and flip `BW_BACKUP_DIR` later.

### Install adapted sync library

Fetches upstream `bitwarden_sync.sh` and strips the hardcoded sample credentials so the wrapper can inject secrets from the environment:

```bash
curl -fsSL -o /tmp/bitwarden_sync_upstream.sh \
  https://raw.githubusercontent.com/martadams89/bitwarden-sync/main/bitwarden_sync.sh

sudo tee /usr/local/lib/bitwarden-sync/adapt_upstream.py > /dev/null <<'PY'
#!/usr/bin/env python3
"""Adapt martadams89/bitwarden-sync standalone script for env-based secrets."""
from pathlib import Path
import sys

src = Path(sys.argv[1]).read_text()
dst = Path(sys.argv[2])

old_header = """SCRIPT_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
cd "$SCRIPT_DIR" || exit 1
BACKUP_DIR="${BW_BACKUP_DIR:-$SCRIPT_DIR/backups}"
BITWARDEN_SYNC_STATE_DIR="${BITWARDEN_SYNC_STATE_DIR:-$SCRIPT_DIR/.bitwarden-sync}"
mkdir -p "$BACKUP_DIR" "$BITWARDEN_SYNC_STATE_DIR"
if ! resolve_device_identifier; then
  exit 1
fi

"""
new_header = """BACKUP_DIR="${BW_BACKUP_DIR:?BW_BACKUP_DIR is required}"
BITWARDEN_SYNC_STATE_DIR="${BITWARDEN_SYNC_STATE_DIR:?BITWARDEN_SYNC_STATE_DIR is required}"
mkdir -p "$BACKUP_DIR" "$BITWARDEN_SYNC_STATE_DIR"
if ! resolve_device_identifier; then
  exit 1
fi

"""
if old_header not in src:
    raise SystemExit("upstream header block not found — check bitwarden-sync version")
body = src.replace(old_header, new_header, 1)

start = body.find("# We need to set some variables")
end = body.find("# Set start time")
if start < 0 or end < 0:
    raise SystemExit("upstream credential block markers not found")
replacement = """# Credentials come from the environment (set by /usr/local/bin/bitwarden-sync).
required=(
  BW_TAR_PASS BW_PASS_SOURCE BW_CLIENTID_SOURCE BW_CLIENTSECRET_SOURCE BW_SERVER_SOURCE
  BW_PASS_DEST BW_CLIENTID_DEST BW_CLIENTSECRET_DEST BW_SERVER_DEST
)
for v in "${required[@]}"; do
  if [ -z "${!v:-}" ]; then
    echo "ERROR: required environment variable $v is not set" >&2
    exit 1
  fi
done

# Set start time"""
body = body[:start] + replacement + body[end + len("# Set start time") :]

body = body.replace("#!/bin/bash\n\nset -o pipefail\n", "#!/usr/bin/env bash\n\nset -euo pipefail\n", 1)
for a, b in [
    ('[ -n "$BW_API_URL_DEST" ]', '[ -n "${BW_API_URL_DEST:-}" ]'),
    ('[ -n "$BW_IDENTITY_URL_DEST" ]', '[ -n "${BW_IDENTITY_URL_DEST:-}" ]'),
    ('[ -n "$BW_DEVICE_IDENTIFIER" ]', '[ -n "${BW_DEVICE_IDENTIFIER:-}" ]'),
    ('[ -n "$BW_IMPORT_LIMIT" ]', '[ -n "${BW_IMPORT_LIMIT:-}" ]'),
]:
    body = body.replace(a, b)

body = body.replace(
    "unset BW_PASS_DEST\nunset BW_CLIENTSECRET_DEST\nunset BW_SERVER_DEST\n",
    "unset BW_PASS_DEST\nunset BW_CLIENTID_DEST\nunset BW_CLIENTSECRET_DEST\nunset BW_SERVER_DEST\n",
)
dst.write_text(body)
print(f"wrote {dst}")
PY
sudo python3 /usr/local/lib/bitwarden-sync/adapt_upstream.py \
  /tmp/bitwarden_sync_upstream.sh /tmp/bitwarden_sync_adapted.sh
sudo install -m 755 -o root -g root /tmp/bitwarden_sync_adapted.sh \
  /usr/local/lib/bitwarden-sync/sync.sh
bash -n /usr/local/lib/bitwarden-sync/sync.sh
rm -f /tmp/bitwarden_sync_upstream.sh /tmp/bitwarden_sync_adapted.sh
```

### Install wrapper

```bash
sudo tee /usr/local/bin/bitwarden-sync > /dev/null <<'EOF'
#!/usr/bin/env bash
# Vaultwarden (source) -> Bitwarden Cloud US (dest) sync wrapper for dxp480tp.
# Decrypts master/archive passwords from OpenSSL files, then runs the adapted
# martadams89/bitwarden-sync body under flock.
set -euo pipefail

export LC_CTYPE=C
export LC_ALL=C

SECRETS_DIR="${BW_SECRETS_DIR:-/var/lib/bitwarden-sync/secrets}"
STATE_DIR="${BITWARDEN_SYNC_STATE_DIR:-/var/lib/bitwarden-sync/state}"
BACKUP_DIR="${BW_BACKUP_DIR:-/data/bitwarden-sync/backups}"
SYNC_LIB="${BW_SYNC_LIB:-/usr/local/lib/bitwarden-sync/sync.sh}"
LOCK_FILE="${BW_LOCK_FILE:-$STATE_DIR/sync.lock}"

decrypt_pass() {
  local enc="$1" key="$2"
  if [[ ! -f "$enc" || ! -f "$key" ]]; then
    echo "ERROR: missing secret files: $enc / $key" >&2
    exit 1
  fi
  openssl enc -d -aes-256-cbc -in "$enc" -pass "file:$key"
}

if [[ ! -f "$SYNC_LIB" ]]; then
  echo "ERROR: sync library not found: $SYNC_LIB" >&2
  exit 1
fi

mkdir -p "$STATE_DIR" "$BACKUP_DIR"

# flock prevents overlapping timer + manual runs (both clear+import dest).
exec 9>"$LOCK_FILE"
if ! flock -n 9; then
  echo "ERROR: another bitwarden-sync run holds $LOCK_FILE" >&2
  exit 1
fi

export BITWARDEN_SYNC_STATE_DIR="$STATE_DIR"
export BW_BACKUP_DIR="$BACKUP_DIR"
export BITWARDENCLI_APPDATA_DIR="${BITWARDENCLI_APPDATA_DIR:-$STATE_DIR/cli}"
mkdir -p "$BITWARDENCLI_APPDATA_DIR"
export BW_DEVICE_IDENTIFIER="${BW_DEVICE_IDENTIFIER:-dxp480tp-bitwarden-sync}"
export BW_DEVICE_NAME="${BW_DEVICE_NAME:-bitwarden-sync}"

# Prefer dedicated encrypted files; fall back to legacy upstream names in SECRETS_DIR.
SOURCE_ENC="${BW_PASS_SOURCE_ENC_FILE:-$SECRETS_DIR/source_pass.enc}"
SOURCE_KEY="${BW_PASS_SOURCE_KEYFILE:-$SECRETS_DIR/source.key}"
DEST_ENC="${BW_PASS_DEST_ENC_FILE:-$SECRETS_DIR/dest_pass.enc}"
DEST_KEY="${BW_PASS_DEST_KEYFILE:-$SECRETS_DIR/dest.key}"
TAR_ENC="${BW_TAR_PASS_ENC_FILE:-$SECRETS_DIR/tar_pass.enc}"
TAR_KEY="${BW_TAR_PASS_KEYFILE:-$SECRETS_DIR/tar.key}"

export BW_PASS_SOURCE
export BW_PASS_DEST
export BW_TAR_PASS
BW_PASS_SOURCE="$(decrypt_pass "$SOURCE_ENC" "$SOURCE_KEY")"
BW_PASS_DEST="$(decrypt_pass "$DEST_ENC" "$DEST_KEY")"
BW_TAR_PASS="$(decrypt_pass "$TAR_ENC" "$TAR_KEY")"
export BW_PASS_SOURCE BW_PASS_DEST BW_TAR_PASS

# API keys / servers come from EnvironmentFile=/etc/bitwarden-sync.env (systemd)
# or the current environment for manual runs.
: "${BW_SERVER_SOURCE:?set BW_SERVER_SOURCE (e.g. https://warden.lehaus.io)}"
: "${BW_CLIENTID_SOURCE:?set BW_CLIENTID_SOURCE}"
: "${BW_CLIENTSECRET_SOURCE:?set BW_CLIENTSECRET_SOURCE}"
: "${BW_SERVER_DEST:?set BW_SERVER_DEST (e.g. https://vault.bitwarden.com)}"
: "${BW_CLIENTID_DEST:?set BW_CLIENTID_DEST}"
: "${BW_CLIENTSECRET_DEST:?set BW_CLIENTSECRET_DEST}"

bash "$SYNC_LIB"
EOF
sudo chmod 755 /usr/local/bin/bitwarden-sync
bash -n /usr/local/bin/bitwarden-sync
```

### Create encrypted password files

Do this once as root. Plaintext files are deleted after encryption. Use the **Vaultwarden** master password for `source`, the **Cloud** master password for `dest`, and a strong random password for archive encryption (`tar`):

```bash
SECRETS=/var/lib/bitwarden-sync/secrets

# Prompt yourself for each password (do not paste into shell history):
read -r -s BW_SOURCE_PLAIN; echo
read -r -s BW_DEST_PLAIN; echo
read -r -s BW_TAR_PLAIN; echo

umask 077
openssl rand -base64 32 | sudo tee "$SECRETS/source.key" > /dev/null
openssl rand -base64 32 | sudo tee "$SECRETS/dest.key" > /dev/null
openssl rand -base64 32 | sudo tee "$SECRETS/tar.key" > /dev/null

printf '%s' "$BW_SOURCE_PLAIN" | sudo openssl enc -aes-256-cbc -salt \
  -out "$SECRETS/source_pass.enc" -pass "file:$SECRETS/source.key"
printf '%s' "$BW_DEST_PLAIN" | sudo openssl enc -aes-256-cbc -salt \
  -out "$SECRETS/dest_pass.enc" -pass "file:$SECRETS/dest.key"
printf '%s' "$BW_TAR_PLAIN" | sudo openssl enc -aes-256-cbc -salt \
  -out "$SECRETS/tar_pass.enc" -pass "file:$SECRETS/tar.key"

unset BW_SOURCE_PLAIN BW_DEST_PLAIN BW_TAR_PLAIN
sudo chown -R bitwarden-sync:bitwarden-sync "$SECRETS"
sudo chmod 600 "$SECRETS"/*
```

### API keys and server URLs

```bash
sudo tee /etc/bitwarden-sync.env > /dev/null <<'EOF'
BW_SERVER_SOURCE=https://warden.lehaus.io
BW_CLIENTID_SOURCE=user.REPLACE_ME
BW_CLIENTSECRET_SOURCE=REPLACE_ME

BW_SERVER_DEST=https://vault.bitwarden.com
BW_CLIENTID_DEST=user.REPLACE_ME
BW_CLIENTSECRET_DEST=REPLACE_ME

BW_SECRETS_DIR=/var/lib/bitwarden-sync/secrets
BITWARDEN_SYNC_STATE_DIR=/var/lib/bitwarden-sync/state
BITWARDENCLI_APPDATA_DIR=/var/lib/bitwarden-sync/state/cli
BW_BACKUP_DIR=/data/bitwarden-sync/backups
BW_SYNC_LIB=/usr/local/lib/bitwarden-sync/sync.sh
BW_DEVICE_IDENTIFIER=dxp480tp-bitwarden-sync
BW_DEVICE_NAME=bitwarden-sync
EOF
sudo chmod 600 /etc/bitwarden-sync.env
sudo chown root:root /etc/bitwarden-sync.env
sudo mkdir -p /var/lib/bitwarden-sync/state/cli
sudo chown -R bitwarden-sync:bitwarden-sync /var/lib/bitwarden-sync/state
```

Replace the four `REPLACE_ME` values with your real API credentials (`sudo nano /etc/bitwarden-sync.env`).

### systemd oneshot + timer

```bash
sudo tee /etc/systemd/system/bitwarden-sync.service > /dev/null <<'EOF'
[Unit]
Description=Mirror Vaultwarden to Bitwarden Cloud US
After=network-online.target vaultwarden.service caddy.service
Wants=network-online.target caddy.service
Requires=vaultwarden.service

[Service]
Type=oneshot
User=bitwarden-sync
Group=bitwarden-sync
EnvironmentFile=/etc/bitwarden-sync.env
ExecStart=/usr/local/bin/bitwarden-sync
Nice=19
# No leftover plaintext passwords in the service environment dump
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/var/lib/bitwarden-sync /data/bitwarden-sync
ProtectHome=true
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
EOF

sudo tee /etc/systemd/system/bitwarden-sync.timer > /dev/null <<'EOF'
[Unit]
Description=Nightly Vaultwarden → Bitwarden Cloud US sync

[Timer]
OnCalendar=*-*-* 23:30:00
Persistent=true
RandomizedDelaySec=5m
AccuracySec=1m

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now bitwarden-sync.timer
systemctl list-timers bitwarden-sync.timer
```

### First-run validation

Test with a single item per type before a full wipe/import of Cloud:

```bash
# Pause the timer while testing
sudo systemctl stop bitwarden-sync.timer

# Limited import (1 item per type) — destination Cloud vault is still cleared first
sudo systemd-run --uid=bitwarden-sync --gid=bitwarden-sync \
  --property=EnvironmentFile=/etc/bitwarden-sync.env \
  --property=Environment=BW_IMPORT_LIMIT=1 \
  --wait --collect /usr/local/bin/bitwarden-sync
```

Confirm the Cloud vault shows the limited import, check logs (`journalctl -u bitwarden-sync.service -e` after a timer/service run), then run a full sync once without `BW_IMPORT_LIMIT` and re-enable the timer:

```bash
sudo systemctl start bitwarden-sync.service
journalctl -u bitwarden-sync.service -e --no-pager
ls -lt /data/bitwarden-sync/backups/
sudo systemctl enable --now bitwarden-sync.timer
```

### Notes

- Keep Vaultwarden `SIGNUPS_ALLOWED=false` after account create (step 14). Do **not** enable Tailscale Funnel for `warden`.
- Encrypted archives under `/data/bitwarden-sync/backups` are pruned after 30 days by the sync script and are covered by daily `/data` snapshots (step 16).
- Cloud mirror is item-level DR, not a substitute for file-level Vaultwarden backups (`db.sqlite3`, `rsa_key.pem`, `attachments/` — see step 14). Prefer SQLite `.backup` into `/data` as well when you harden backups.

## 15. Set up Caddy for HTTPS (`lehaus.io` + `lehaus.me`)

### Install Caddy with the Porkbun DNS module (NAS)

Stock Arch `caddy` does not include Porkbun support. Prefer a **prebuilt** custom binary from Caddy’s download API (no Go toolchain on the NAS). Do **not** install the Arch `caddy` package — it would conflict with `/usr/local/bin` and could overwrite a custom binary on upgrade.

```bash
curl -fsSL -o /tmp/caddy \
  "https://caddyserver.com/api/download?os=linux&arch=amd64&p=github.com%2Fcaddy-dns%2Fporkbun"
chmod +x /tmp/caddy
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
rm /tmp/caddy
/usr/local/bin/caddy version
```

**Alternative — build on the NAS with xcaddy** (needs Go; builds can use several GB of `/tmp` and RAM):

```bash
sudo pacman -S --needed go
paru -S --needed xcaddy
# run as your normal user — do NOT use sudo for xcaddy build
xcaddy build --with github.com/caddy-dns/porkbun --output /tmp/caddy
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
rm /tmp/caddy
```

If the xcaddy build fails on a recent Caddy release, pin an older version:

```bash
xcaddy build v2.9.1 --with github.com/caddy-dns/porkbun --output /tmp/caddy
sudo install -m 755 /tmp/caddy /usr/local/bin/caddy
rm /tmp/caddy
```

Allow the `caddy` user to bind port 443 via `AmbientCapabilities` in the Caddy unit below.

Confirm the module is present:

```bash
/usr/local/bin/caddy list-modules | grep -i porkbun
```

### Enable Porkbun API access

1. Log in to the [Porkbun dashboard](https://porkbun.com/).
2. Open **Details** for **both** `lehaus.io` and `lehaus.me` → enable **API Access** on each domain (DNS-01 needs API for whichever names Caddy requests certs for).
3. Go to **Account** → **API Access** → create a key (e.g. `caddy-lehaus`).
4. Save the API key and secret key.

Store credentials on the NAS (not in the Caddyfile). Config and secrets live under `/var/lib/caddy`:

```bash
sudo nano /var/lib/caddy/porkbun.env

PORKBUN_API_KEY=pk1_...
PORKBUN_SECRET_API_KEY=sk1_...
```

```bash
sudo chown caddy:caddy /var/lib/caddy/porkbun.env
sudo chmod 600 /var/lib/caddy/porkbun.env
```


### Create DNS records in Porkbun

Create the same records on **both** domains (`lehaus.io` and `lehaus.me`):

| Type | Host | Answer | TTL |
|------|------|--------|-----|
| A | `*` | `<TS_IP>` | 600 |
| A | `dns` | `<PI_TS_IP>` | 600 |

The wildcard covers NAS services (`qui.lehaus.io` / `qui.lehaus.me`, etc.). The `dns` record overrides the wildcard for `dns.lehaus.io` / `dns.lehaus.me` only (`<PI_TS_IP>` = `tailscale ip -4` on **`rpiv`** — Technitium; see [`../rpiv/post_install.md`](../rpiv/post_install.md). Legacy `pihole` → **rpcmiv** is retired).

Verify from a tailnet device:

```bash
dig +short sonarr.lehaus.io
dig +short sonarr.lehaus.me
dig +short dns.lehaus.io
dig +short dns.lehaus.me
```

Each pair should return `<TS_IP>` / `<PI_TS_IP>` respectively.

### Configure Caddy on the NAS

### Static Tailscale bind address

Caddy binds **only** to the Tailscale IPv4 (`default_bind {$TS_IP}`). Write **`/var/lib/caddy/tailscale.env` once** — the address rarely changes. Rewrite it only if `tailscale ip -4` ever differs, then `sudo systemctl restart caddy`.

```bash
echo "TS_IP=$(tailscale ip -4)" | sudo tee /var/lib/caddy/tailscale.env >/dev/null
sudo chown caddy:caddy /var/lib/caddy/tailscale.env
sudo chmod 600 /var/lib/caddy/tailscale.env
cat /var/lib/caddy/tailscale.env
```

Optional AAAA later: add `TS_IP6=…` and `default_bind {$TS_IP} {$TS_IP6}`.

### Wait until that IP exists (boot gate)

`tailscaled` can be “active” before `100.x` is on the interface. This oneshot **reads** the static `TS_IP` and blocks until that address appears — it does **not** overwrite the env file. Caddy starts only after the gate succeeds. Keep the `(tailnet)` ACL as defense in depth.

```bash
sudo tee /usr/local/bin/caddy-wait-tailscale-ip >/dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
envf=/var/lib/caddy/tailscale.env
if [[ ! -f "$envf" ]]; then
  echo "ERROR: missing $envf — write TS_IP=100.x.y.z once before enabling Caddy" >&2
  exit 1
fi
ts_ip="$(grep -E '^TS_IP=' "$envf" | head -n1 | cut -d= -f2- | tr -d '[:space:]')"
if [[ "$ts_ip" != 100.* ]]; then
  echo "ERROR: TS_IP in $envf must be a Tailscale CGNAT address (100.x), got: '${ts_ip:-empty}'" >&2
  exit 1
fi
deadline=$((SECONDS + 120))
while (( SECONDS < deadline )); do
  if ip -4 -o addr show | awk '{print $4}' | cut -d/ -f1 | grep -Fxq "$ts_ip"; then
    echo "Tailscale IP $ts_ip is present — Caddy may bind"
    exit 0
  fi
  sleep 1
done
echo "ERROR: $ts_ip not assigned to any interface within 120s" >&2
exit 1
EOF
sudo chmod 755 /usr/local/bin/caddy-wait-tailscale-ip

sudo tee /etc/systemd/system/caddy-wait-tailscale-ip.service >/dev/null <<'EOF'
[Unit]
Description=Wait for static Tailscale IP before Caddy bind
After=network-online.target tailscaled.service
Requires=tailscaled.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/caddy-wait-tailscale-ip
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
```


**Plex exception:** leave Plex listening for Remote Access / streaming (do **not** bind `:32400` to localhost). `plex.lehaus.io` / `plex.lehaus.me` via Caddy are tailnet-only metadata UI; watching still goes through Plex’s own remote path. Backend *arr / qBit / Qui / autobrr / Vaultwarden should still bind `127.0.0.1` (see [HTTPS-only lockdown](#enforce-https-only-recommended) below).

#### 1. Caddy systemd unit

Based on the [official Caddy unit](https://github.com/caddyserver/dist/blob/master/init/caddy.service), with `Requires=caddy-wait-tailscale-ip.service`, validate-on-start, and restart policy similar to the Arch package. **Do not add `NoNewPrivileges=true`** — it breaks port 443 with this layout.

```bash
sudo nano /etc/systemd/system/caddy.service
```

```ini
[Unit]
Description=Caddy
Documentation=https://caddyserver.com/docs/
After=network-online.target caddy-wait-tailscale-ip.service
Wants=network-online.target
Requires=caddy-wait-tailscale-ip.service
StartLimitIntervalSec=14400
StartLimitBurst=10

[Service]
Type=notify
User=caddy
Group=caddy
Environment=HOME=/var/lib/caddy
Environment=XDG_CONFIG_HOME=/var/lib/caddy
EnvironmentFile=/var/lib/caddy/porkbun.env
EnvironmentFile=/var/lib/caddy/tailscale.env
ExecStartPre=/usr/local/bin/caddy validate --config /var/lib/caddy/Caddyfile
ExecStart=/usr/local/bin/caddy run --environ --config /var/lib/caddy/Caddyfile
ExecReload=/usr/local/bin/caddy reload --config /var/lib/caddy/Caddyfile --force
Restart=on-abnormal
TimeoutStopSec=5s
LimitNOFILE=1048576
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/var/lib/caddy
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

#### 2. Caddyfile

```bash
sudo nano /var/lib/caddy/Caddyfile
```

```caddyfile
{
    email admin@lehaus.io
    default_bind {$TS_IP}
    acme_dns porkbun {
        api_key {env.PORKBUN_API_KEY}
        api_secret_key {env.PORKBUN_SECRET_API_KEY}
    }
}

(tailnet) {
    # Match requests that are NOT from Tailscale IPs
    @blocked not remote_ip 100.64.0.0/10
    respond @blocked "Unauthorized" 403

    tls {
        resolvers 1.1.1.1
    }
}

# Pass original Host / client IP (Caddy already adds X-Forwarded-* by default)
(proxy_headers) {
    header_up Host {host}
    header_up X-Real-IP {remote_host}
}

# Both domains stay live so you can cut over gradually (.io → .me).
qbit.lehaus.io, qbit.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:8080 {
        import proxy_headers
    }
}

sonarr.lehaus.io, sonarr.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:8989 {
        import proxy_headers
    }
}

radarr.lehaus.io, radarr.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:7878 {
        import proxy_headers
    }
}

prowlarr.lehaus.io, prowlarr.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:9696 {
        import proxy_headers
    }
}

autobrr.lehaus.io, autobrr.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:7474 {
        import proxy_headers
    }
}

qui.lehaus.io, qui.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:7476 {
        import proxy_headers
    }
}

warden.lehaus.io, warden.lehaus.me {
    import tailnet
    reverse_proxy 127.0.0.1:8000 {
        import proxy_headers
    }
}

plex.lehaus.io, plex.lehaus.me {
    import tailnet
    reverse_proxy https://127.0.0.1:32400 {
        import proxy_headers
        transport http {
            tls_insecure_skip_verify
        }
    }
}
```

The global `email admin@lehaus.io` is used for Let's Encrypt account notices (either address is fine).

```bash
sudo chown caddy:caddy /var/lib/caddy/Caddyfile
```

### Start Caddy on the NAS

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now caddy-wait-tailscale-ip.service caddy.service
systemctl status caddy-wait-tailscale-ip caddy --no-pager
```

Verify:

```bash
cat /var/lib/caddy/tailscale.env
ss -tlnp | grep caddy   # expect 100.x:443 — not *:443
curl -sI https://sonarr.lehaus.io | head -3
curl -sI https://sonarr.lehaus.me | head -3
```

Caddy listens on the Tailscale IP only; `(tailnet)` ACL still requires `100.64.0.0/10`.

### HTTPS access (NAS)

Either TLD works for every service (same upstream):

| Service     | `lehaus.io`                         | `lehaus.me`                         |
|-------------|-------------------------------------|-------------------------------------|
| Qui         | `https://qui.lehaus.io`             | `https://qui.lehaus.me`             |
| qBittorrent | `https://qbit.lehaus.io`            | `https://qbit.lehaus.me`            |
| Sonarr      | `https://sonarr.lehaus.io`          | `https://sonarr.lehaus.me`          |
| Radarr      | `https://radarr.lehaus.io`          | `https://radarr.lehaus.me`          |
| Prowlarr    | `https://prowlarr.lehaus.io`        | `https://prowlarr.lehaus.me`        |
| autobrr     | `https://autobrr.lehaus.io`         | `https://autobrr.lehaus.me`         |
| Vaultwarden | `https://warden.lehaus.io` (canonical `DOMAIN`) | `https://warden.lehaus.me` (Caddy only until you flip `DOMAIN`) |
| Plex (web)  | `https://plex.lehaus.io/web`        | `https://plex.lehaus.me/web`        |

### Login and session cookies

Caddy forwards `Set-Cookie` and sets `X-Forwarded-*` by default — cookie problems are almost always **app auth settings** or using mixed URLs (`http://<TS_IP>:port` vs `https://….lehaus.io` / `.me` are different cookie jars). After HTTPS works, pick one hostname per app and stick to it (don’t bounce between `.io` and `.me` in the same browser profile if sessions act weird).

**Sonarr / Radarr / Prowlarr** — Settings → General → Security:

| Setting | Value |
|---------|--------|
| Authentication | **Forms** (Login Page) — **not** Basic; Basic never remembers login across browser restarts |
| Authentication Required | **Enabled** (recommended once everything is only behind Caddy) |
| Login | Check **Remember Me** |

If you previously used Basic, switch to Forms, log in once with Remember Me, and clear old Basic credentials from the browser password manager if the login loop persists.

**autobrr** — on the login page leave **Remember me** checked (default). Sessions last ~30 days when that is on. Caddy’s default `X-Forwarded-Proto: https` is what lets autobrr mark the cookie `Secure`; no extra Caddy headers are required.

**Qui** — the web UI session cookie is a **browser session** cookie (`Persist=false`): it is cleared when you fully quit the browser. That is Qui’s default behavior, not a Caddy misconfig. Stay on one Qui hostname (`qui.lehaus.io` or `qui.lehaus.me`); do not mix with `:7476`.

**qBittorrent** — WebUI sessions time out (often ~1 hour). Raise `WebUI\SessionTimeout` (seconds) in `/var/lib/qbittorrent/.config/qBittorrent/qBittorrent.conf` if you want longer sessions, then restart `qbittorrent-nox@qbt`.

**Plex** — signing in is via **plex.tv** (tokens / browser storage), not a Servarr-style cookie. Set Custom server access URLs (below), then sign out and back in once on a Caddy Plex URL. Plex apps keep using normal remote access; this URL is mainly for the web metadata UI.

**Browser** — disable “clear cookies on quit” / container tabs for `lehaus.io` / `lehaus.me` while testing. Confirm in DevTools → Application → Cookies that the app host has a cookie with **Secure** and (for \*arr with Remember Me) a real expiry, not only “Session”.

### Plex (Remote Access streaming + tailnet metadata UI)

**Streaming stays on Plex Remote Access** (off-tailnet apps / `:32400`). Caddy does **not** terminate or replace that path. `https://plex.lehaus.io` / `https://plex.lehaus.me` are only tailnet convenience URLs for the web metadata UI.

Both hosts are covered by each domain’s wildcard `A` record.

In Plex → **Settings → Network** (admin account):

1. **Custom server access URLs** — add both (include `:443` so the web UI does not assume port 32400 when opened via Caddy):
   ```
   https://plex.lehaus.io:443,https://plex.lehaus.me:443
   ```
   This stops the web app from redirecting to `:32400` or the wrong host when you open the Caddy URL.
2. Leave **Remote Access** enabled (required for normal Plex app streaming away from the tailnet).

Open either `https://plex.lehaus.io/web` or `https://plex.lehaus.me/web` from any tailnet device for library/metadata. Use Plex apps (Remote Access) for watching.

If you get **502 Bad Gateway**, Plex is probably serving HTTPS on `:32400` — use the `https://127.0.0.1:32400` upstream with `tls_insecure_skip_verify` in the Caddyfile block above (not plain `reverse_proxy 127.0.0.1:32400`). Verify from the NAS:

```bash
curl -sI http://127.0.0.1:32400/web | head -3
curl -skI https://127.0.0.1:32400/web | head -3
curl -sI https://plex.lehaus.io/web | head -5
curl -sI https://plex.lehaus.me/web | head -5
sudo journalctl -u caddy -n 30 --no-pager
```

After editing `/var/lib/caddy/Caddyfile`, reload: `sudo systemctl reload caddy`.

**Do not** bind Plex to `127.0.0.1` in the [HTTPS-only lockdown](#enforce-https-only-recommended) below — Remote Access streaming and client discovery need Plex on its normal listen address / `:32400`.

### Enforce HTTPS-only (recommended)

After confirming HTTPS works, bind each *arr / download UI to `127.0.0.1` so it is only reachable through Caddy. **Skip Plex** — Remote Access must keep `:32400` reachable.

**qBittorrent** — in `/var/lib/qbittorrent/.config/qBittorrent/qBittorrent.conf`:

```ini
[Preferences]
WebUI\Address=127.0.0.1
```

**Qui** — in `/etc/systemd/system/qui.service.d/override.conf`, change the bind address:

```ini
Environment=QUI__HOST=127.0.0.1
```

**autobrr** — in `/var/lib/autobrr/config.toml`:

```toml
host = "127.0.0.1"
```

**Sonarr / Radarr / Prowlarr** — in each app's `config.xml`, set `<BindAddress>127.0.0.1</BindAddress>` (under Settings → General in the web UI, or edit the file directly while the service is stopped).

**Vaultwarden** — skip; `ROCKET_ADDRESS=127.0.0.1` in step 14.

**Plex** — **skip** (exception). Keep default listen + **Remote Access** for streaming; use `https://plex.lehaus.io/web` or `https://plex.lehaus.me/web` on the tailnet for metadata only — never lock down `:32400`.

Restart affected services:

```bash
sudo systemctl restart qbittorrent-nox@qbt qui sonarr radarr prowlarr autobrr
```

Confirm direct tailnet access no longer works (should time out or refuse):

```bash
curl -m 3 http://<TS_IP>:8989 || echo "blocked as expected"
```

HTTPS via Caddy should still work from any tailnet device.

## 16. Set up Btrfs data SSD

This sets up a single 2.5" SSD at `/data` with a subvolume layout that supports incremental backups via `btrfs send/receive` when a second SSD is added later.

Replace **`/dev/sdX`** below with the actual device (e.g. `/dev/sde`). Confirm with `lsblk` first — these steps are destructive.

### Partition and format

```bash
# Wipe existing signatures to ensure a clean start
sudo wipefs -a /dev/sdX

# Create the Btrfs filesystem with the label "data"
sudo mkfs.btrfs -f -L data /dev/sdX
```

### Create subvolume layout

```bash
# Create a temporary mount point and mount the drive root
sudo mkdir -p /mnt/tmp_root
sudo mount /dev/sdX /mnt/tmp_root

# Create subvolumes for your data and your snapshots
# Using '@' is a common convention to identify top-level subvolumes
sudo btrfs subvolume create /mnt/tmp_root/@data
sudo btrfs subvolume create /mnt/tmp_root/@snapshots

# Clean up temporary mount
sudo umount /mnt/tmp_root
```

### Mount subvolumes

```bash
# Create the permanent mount point
sudo mkdir -p /data

# Mount the @data subvolume
sudo mount -o noatime,compress=zstd:1,subvol=@data /dev/sdX /data

# Inside your data subvolume, create a folder to access your snapshots
sudo mkdir -p /data/.snapshots

# Mount the @snapshots subvolume into that folder
sudo mount -o noatime,compress=zstd:1,subvol=@snapshots /dev/sdX /data/.snapshots
```

### Add to fstab

```bash
sudo nano /etc/fstab

# data
UUID=<drive uuid>  /data             btrfs  noatime,compress=zstd:1,subvol=@data       0 0
UUID=<drive uuid>  /data/.snapshots  btrfs  noatime,compress=zstd:1,subvol=@snapshots  0 0
```

Verify fstab works (the `.snapshots` dir persists inside `@data` so `mount -a` will find it):

```bash
sudo umount /data/.snapshots
sudo umount /data
sudo mount -a
mountpoint /data
mountpoint /data/.snapshots
```

### Create snapshot script

```bash
sudo nano /usr/local/bin/daily-data-snapshot.sh

#!/usr/bin/env bash
# Strict mode: Exit on error, undefined vars, or pipe failures
set -euo pipefail

# CONFIGURATION
SOURCE_SUBVOL="/data"
SNAP_DIR="/data/.snapshots"
# Naming with date for easy sorting and send/receive identification
TIMESTAMP=$(date +%Y-%m-%d)
KEEP=14

# 1. Create a new read-only snapshot
# Snapshots must be read-only (-r) to be used with 'btrfs send'
if [ ! -d "${SNAP_DIR}/${TIMESTAMP}" ]; then
    btrfs subvolume snapshot -r "$SOURCE_SUBVOL" "${SNAP_DIR}/${TIMESTAMP}"
    echo "Created daily snapshot: ${TIMESTAMP}"
else
    echo "Snapshot for ${TIMESTAMP} already exists. Skipping."
fi

# 2. Cleanup old snapshots
# List snapshots in the directory, sort them, and identify which to delete
mapfile -t ALL_SNAPS < <(ls -1d "${SNAP_DIR}"/20* 2>/dev/null | sort)

if (( ${#ALL_SNAPS[@]} > KEEP )); then
    # Calculate how many to delete to keep exactly $KEEP
    NUM_TO_DELETE=$(( ${#ALL_SNAPS[@]} - KEEP ))
    DELETION_LIST=("${ALL_SNAPS[@]:0:NUM_TO_DELETE}")
    
    for old_snap in "${DELETION_LIST[@]}"; do
        echo "Deleting old snapshot: $old_snap"
        btrfs subvolume delete "$old_snap"
    done
fi
```
CHMOD it:

```bash
sudo chmod +x /usr/local/bin/daily-data-snapshot.sh
```

Test it:

```bash
sudo /usr/local/bin/daily-data-snapshot.sh
ls /data/.snapshots/
```

### Create systemd timer and service for daily snapshots

```bash
# Service
sudo nano /etc/systemd/system/daily-data-snapshot.service

[Unit]
Description=Daily Data Snapshot
Requires=data.mount
After=data.mount

[Service]
Type=oneshot
ExecStart=/usr/local/bin/daily-data-snapshot.sh
# Runs the script with lower priority so it doesn't slow down the PC
Nice=19
IOSchedulingClass=idle

# Timer
sudo nano /etc/systemd/system/daily-data-snapshot.timer

[Unit]
Description=Create daily data snapshots

[Timer]
# Run every day at 12:00 AM
OnCalendar=daily
# If the PC was off at midnight, run it immediately on boot
Persistent=true

[Install]
WantedBy=timers.target

# Enable timer
sudo systemctl daemon-reload
sudo systemctl enable --now daily-data-snapshot.timer

# Verify timer is active
systemctl list-timers daily-data-snapshot.timer
```

## 17. (Future) Add backup SSD with btrfs send/receive

When the second SSD arrives, format it, do an initial full send, then incremental sends going forward.

### Format and create matching subvolumes

Replace `/dev/sdY` with the actual device.

```bash
sudo wipefs -af /dev/sdY
echo 'label: gpt
type=linux' | sudo sfdisk /dev/sdY
sudo udevadm settle --timeout=10
sudo mkfs.btrfs -f -L databackup /dev/sdY1

sudo mkdir -p /mnt/temp
sudo mount /dev/sdY1 /mnt/temp
sudo btrfs subvolume create /mnt/temp/@data
sudo btrfs subvolume create /mnt/temp/@snapshots
sudo umount /mnt/temp
sudo rmdir /mnt/temp
```

### Mount the backup drive

```bash
sudo mkdir -p /backup
sudo mount -o noatime,compress=zstd:1,subvol=@data LABEL=databackup /backup
sudo mkdir -p /backup/.snapshots
sudo mount -o noatime,compress=zstd:1,subvol=@snapshots LABEL=databackup /backup/.snapshots
```

Add to fstab:

```bash
sudo tee -a /etc/fstab > /dev/null <<'FSTAB'

# Btrfs backup SSD
LABEL=databackup  /backup             btrfs  noatime,compress=zstd:1,subvol=@data       0 0
LABEL=databackup  /backup/.snapshots  btrfs  noatime,compress=zstd:1,subvol=@snapshots  0 0
FSTAB
```

### Initial full send

```bash
LATEST=$(ls -1d /data/.snapshots/2* | sort | tail -1)
sudo btrfs send "$LATEST" | sudo btrfs receive /backup/.snapshots/
echo "Full send complete: $LATEST"
```

### Incremental sends

After the initial send, subsequent backups only transfer the delta:

```bash
PREV="<previous snapshot name>"
LATEST=$(ls -1d /data/.snapshots/2* | sort | tail -1)
sudo btrfs send -p "/data/.snapshots/${PREV}" "$LATEST" | sudo btrfs receive /backup/.snapshots/
```

### Create automated backup script

```bash
sudo tee /usr/local/bin/btrfs-backup-data > /dev/null << 'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail

SRC="/data/.snapshots"
DST="/backup/.snapshots"

if ! mountpoint -q /backup; then
  echo "ERROR: /backup is not mounted"
  exit 1
fi

LATEST=$(ls -1d "${SRC}"/2* 2>/dev/null | sort | tail -1)
if [[ -z "$LATEST" ]]; then
  echo "ERROR: No snapshots found in ${SRC}"
  exit 1
fi

LATEST_NAME=$(basename "$LATEST")

if [[ -d "${DST}/${LATEST_NAME}" ]]; then
  echo "Backup already up to date: ${LATEST_NAME}"
  exit 0
fi

PREV_ON_DST=$(ls -1d "${DST}"/2* 2>/dev/null | sort | tail -1)

if [[ -z "$PREV_ON_DST" ]]; then
  echo "No previous backup found — doing full send"
  btrfs send "$LATEST" | btrfs receive "$DST"
else
  PREV_NAME=$(basename "$PREV_ON_DST")
  echo "Incremental send: ${PREV_NAME} -> ${LATEST_NAME}"
  btrfs send -p "${SRC}/${PREV_NAME}" "$LATEST" | btrfs receive "$DST"
fi

echo "Backup complete: ${LATEST_NAME}"
SCRIPT
sudo chmod +x /usr/local/bin/btrfs-backup-data
```

### Automate with a timer

```bash
sudo tee /etc/systemd/system/btrfs-backup-data.service > /dev/null << 'EOF'
[Unit]
Description=Btrfs incremental backup of /data to /backup
After=data.mount backup.mount

[Service]
Type=oneshot
ExecStart=/usr/local/bin/btrfs-backup-data
EOF

sudo tee /etc/systemd/system/btrfs-backup-data.timer > /dev/null << 'EOF'
[Unit]
Description=Daily Btrfs backup of /data

[Timer]
OnCalendar=*-*-* 02:00:00
AccuracySec=1h
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now btrfs-backup-data.timer
```

## 18. Offsite `/media` backup → `rpib` (btrfs send/receive)

For a second copy of the **media** pool (not the `/data` SSD above), use Pi **`rpib`**: SATA HAT btrfs RAID0 receive target. Full scripts, SSH trust, and timers live in [`../rpib/post_install.md`](../rpib/post_install.md) §9 (`btrfs-backup-media-to-rpib`). Requires read-only snaps under `/media/.snapshots` on this NAS first.

### Lab package sync (send side)

Installer already pulls `btrfs-progs`, `zstd`, `smartmontools`, `ethtool`, `git`, `openssh`. For parity with `rpib` receive and shared dig/fail2ban across the lab ([`../rpiv/lab-baseline.md`](../rpiv/lab-baseline.md)):

```bash
sudo pacman -S --needed bind fail2ban mbuffer pv hdparm
# dig ← bind; mbuffer/pv speed btrfs send|ssh|receive
sudo systemctl enable --now fail2ban
```
