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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container runs with `restart_policy: unless-stopped` and maps host port 8088 to container port 80. The EE Kanban static web server uses `python3 -m http.server 8088` under systemd with `Restart=always`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Working Inside the Read-Only Root

Because the root is immutable, persistent system changes (fstab entries, systemd enables) must be written into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This chroots into the underlying read-only layer, allowing fstab edits and service enables to survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook → mounts tmpfs overlay on SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` (fstab entry persisted in base image).
4. **Services** start: Docker, smbd, ee-kanban-web.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 2 | `sandbox-immutable.yml` | Install overlayroot, rebuild initramfs |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base image |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba + Kanban web |

### Systemd Unit: ee-kanban-web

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

### Drift Status

The node reports **zero drift** — all defined roles are detected, status is `active`, and no loaded models are present. This is expected for a sandbox node that runs ephemeral workloads rather than persistent inference services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — a system file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | A service that implements the SMB/CIFS protocol, allowing Linux to share files with Windows and other systems. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **chroot** | Change root — temporarily alter the apparent root directory for a process, used here to write to the base image beneath the overlay. |
| **noatime** | A mount option that skips updating file access timestamps, reducing write overhead. |
| **nofail** | A mount option that prevents boot failure if the device is unavailable. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:36 AM EST.*
