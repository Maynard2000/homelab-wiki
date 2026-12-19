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
| `ee-kanban-web` | 8088 | systemd (python3 http.server) |
| `nginx_sandbox` | 8088→80 | Docker (nginx:alpine) |
| `smbd` | 445 | Samba (`[ee-workspace]`) |
| `docker` | — | Container runtime |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Key systemd Unit: ee-kanban-web

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

---

## Deployment & Wiring

### Bootstrapping Order

The playbooks must run in sequence on first provisioning:

1. **`fix_sandbox_usb_quirk.yml`** — Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`, then reboots (120 s timeout).
2. **`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 (`-L ee-ssd -E nodiscard`), mounts to `/mnt/ssd`, and persists the fstab entry inside the overlay via `overlayroot-chroot`.
3. **`sandbox-immutable.yml`** — Installs `overlayroot`, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and runs `update-initramfs -u` to activate the hook.
4. **`enable_sandbox_services.yml`** — Uses `overlayroot-chroot` to `systemctl enable docker.service smbd.service` inside the persistent base, then starts both and launches `docker compose up -d` from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Ensures Docker is installed, adds `maynard` to the `docker` group, runs `nginx:alpine` with port mapping `8088:80`, and verifies HTTP 200 on `:8088`.
6. **`deploy_ee_kanban_sandbox.yml`** — Configures the Samba share and creates the `ee-kanban-web` systemd unit.

### Overlayroot-Chroot Pattern

Because the root is read-only, any change that must survive reboots (fstab entries, enabled services) is written into the base image using:

```bash
overlayroot-chroot /bin/bash -c '<command>'
```

This chroots into the underlying SD-card filesystem, bypassing the tmpfs overlay.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **drift: none** — all defined roles match detected reality. No services are formally defined in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel to mount the real root. |
| **ext4** | Fourth Extended filesystem, the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM tells SSDs which blocks are unused; `nodiscard` disables this (useful over USB). |
| **USB quirk** | A kernel flag forcing specific USB device behavior (here, bypassing UAS for reliability). |
| **fstab** | `/etc/fstab` — file listing filesystems to mount at boot. |
| **systemd** | Linux init system and service manager; units define how daemons start/stop. |
| **Samba / smbd** | SMB/CIFS file-sharing implementation for Linux; `smbd` is the daemon. |
| **Docker Compose** | Tool for defining and running multi-container applications via YAML. |
| **Ansible playbook** | A YAML file describing automation tasks to run on remote hosts. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated build-test-deploy pipelines. |
| **drift** | Difference between declared intent (defined) and observed reality (detected). |
| **chroot** | Change-root: temporarily alter the apparent root directory for a process. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:40 PM EST.*
