# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI/CD environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB SSD:

| Component | Detail |
|---|---|
| Device | ASMedia `174c:55aa` |
| Filesystem | ext4, label `ee-ssd` |
| Mount point | `/mnt/ssd` |
| Mount options | `defaults,noatime,nofail` |

A USB storage quirk (`usb-storage.quirks=174c:55aa:u`) is applied via `/boot/firmware/cmdline.txt` to ensure reliable device enumeration. The `nodiscard` flag on the ext4 format avoids TRIM commands over USB.

### Roles

The node carries three defined roles, all confirmed as detected with **zero drift**:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

---

## Configuration & Components

### Playbook Inventory

All sandbox configuration is managed through Ansible playbooks in `~/homelab-iac`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd / Python HTTP |
| Samba (`smbd`) | — | File share |
| Docker | — | Container runtime |

The Nginx container maps host port `8088` to container port `80` and uses `restart_policy: unless-stopped`. The EE Kanban static web server runs as a systemd unit (`ee-kanban-web.service`) serving from `/srv/ee-workspace/web` via `python3 -m http.server 8088`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes into the underlying read-only layer so the change survives reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook (installed by `update-initramfs -u`).
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **overlayroot** mounts tmpfs overlay (1536 MB) on top of the SD card base.
4. **fstab** (persisted via `overlayroot-chroot`) mounts `LABEL=ee-ssd` at `/mnt/ssd`.
5. **systemd** starts Docker, Samba, and any enabled services.

### Key Playbook Details

**`sandbox-immutable.yml`** — Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs. The config file includes a comment documenting the disable-patch-re-enable workflow.

**`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the base image via `overlayroot-chroot`.

**`fix_sandbox_usb_quirk.yml`** — Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

**`enable_sandbox_services.yml`** — Enables `docker.service` and `smbd.service` inside the base image via `overlayroot-chroot`, then starts them in the live overlay. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** — Ensures Docker is installed, adds user `maynard` to the `docker` group, pulls `nginx:alpine`, runs it on port `8088:80`, and verifies HTTP 200 with a retry loop (10 attempts, 2-second delay).

**`deploy_ee_kanban_sandbox.yml`** — Configures the Samba `[ee-workspace]` share via `blockinfile`, creates `ee-kanban-web.service` as a systemd unit running `python3 -m http.server 8088` from `/srv/ee-workspace/web`, and restarts both services via handlers.

### Node Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |
| Loaded models | none |

The node is fully aligned between intent and reality — no drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 format option that disables TRIM/discard operations, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the protocol Windows uses for file sharing). `smbd` is the daemon. |
| **Docker Com

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:41 AM EST.*
