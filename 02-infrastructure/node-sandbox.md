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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Read-Only Root

Because the root filesystem is immutable, standard package installation and systemd enablement won't persist. The playbooks work around this using `overlayroot-chroot`, which executes commands inside the overlay's writable layer:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This pattern is used in `enable_sandbox_services.yml` to enable Docker and Samba, and in `setup_sandbox_ssd.yml` to write the persistent `/etc/fstab` entry.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban Web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, persistent |
| Docker | — | systemd, persistent |

The Nginx container runs `nginx:alpine` with host port 8088 mapped to container port 80, using `restart_policy: unless-stopped`. The EE Kanban web service is a lightweight Python HTTP server (`python3 -m http.server 8088`) serving static files from `/srv/ee-workspace/web`.

### Samba Share: EE Workspace

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (no guest access)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes tmpfs overlay
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **systemd** mounts `/mnt/ssd` via `LABEL=ee-ssd` from `/etc/fstab`
4. **Services** start: Docker, Samba, `ee-kanban-web`

### Key Deployment Commands

| Action | Command |
|---|---|
| Deploy immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | Add `-e overlay_mode=disabled`, reboot, patch, re-enable |
| Format SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB enumeration | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### systemd Unit: ee-kanban-web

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

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node profile (`services.defined: []`), meaning service management is handled entirely through playbooks rather than the central inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem that loses all data on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection |
| **USB quirk** | A kernel flag that overrides default USB device behavior to fix enumeration or compatibility issues |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **Samba (smbd)** | A service that provides file sharing over SMB/CIFS protocol, compatible with Windows |
| **Nginx** | A high-performance web server and reverse proxy |
| **Docker** | A platform for running applications in isolated containers |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure systems over SSH |
| **Drift** | The difference between defined (desired) state and detected (actual) state in infrastructure |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points to be mounted at boot |
| **noatime** | Mount option that skips updating file access timestamps, reducing writes |
| **nofail** | Mount option that allows boot to continue even if the device is missing |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:17 PM EST.*
