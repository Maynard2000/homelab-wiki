# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

---

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with this bridge chipset.

### Services & Workloads

Despite the immutable root, services can be enabled persistently by writing into the overlay's chroot. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service`, then starts them immediately.

| Service | Port | Purpose |
|---------|------|---------|
| Docker | — | Container runtime |
| Samba (`smbd`) | 445 | File sharing (`ee-workspace`) |
| `ee-kanban-web` | 8088 | Static Kanban HTML server |
| Nginx (container) | 8088→80 | Reverse proxy / static content |

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and deploys a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from the workspace's `web/` subdirectory.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container via Docker Compose, mapping host port 8088 to container port 80, with a health-check loop that polls until HTTP 200 is returned.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel quirk for USB SSD |
| 2 | `sandbox-immutable.yml` | Enable overlayroot |
| 3 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 4 | `enable_sandbox_services.yml` | Docker + Samba persist |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + web server |
| 6 | `sandbox_nginx.yml` | Nginx container (alt. to #5) |

### Systemd Units

The `ee-kanban-web.service` unit is deployed to `/etc/systemd/system/` with mode `0644`:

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

Handlers trigger `daemon_reload` and service restart on change.

### Key Ports

| Port | Protocol | Service |
|------|----------|---------|
| 445 | SMB | Samba file share |
| 8088 | HTTP | Kanban web / Nginx |

### Operational Notes

- **Reboot resets everything** on the root filesystem. Persistent state must live on `/mnt/ssd`.
- Docker containers and their volumes should be stored under `/mnt/ssd` to survive reboots.
- The `overlayroot-chroot` command is the only way to make persistent system-level changes (systemd enables, fstab edits) without disabling the overlay.
- No Tailscale route advertisement is configured on this node — that role belongs to the router.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Debian/Ubuntu mechanism that mounts a read-only root filesystem with a writable RAM (tmpfs) overlay on top. All writes go to the overlay and vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Data is lost on power-off or reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — configuration file listing filesystems to mount at boot. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **Samba / smbd** | SMB/CIFS file-sharing protocol implementation for Linux; `smbd` is the daemon process. |
| **drift** | The difference between defined (desired) state and detected (actual) state of a node. Zero drift means the system matches its declared configuration. |
| **chroot** | Change root — temporarily changing the apparent root directory for a process. Here, `overlayroot-chroot` lets you write into the persistent base image despite the active overlay. |
| **ASMedia 174c:55aa** | A USB-to-SATA bridge chipset; requires a kernel quirk (`usb-storage.quirks=…:u`) on some Raspberry Pi models to enumerate reliably. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:16 AM EST.*
