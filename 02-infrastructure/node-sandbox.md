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
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

The Nginx container maps host port `8088` to container port `80` using the `nginx:alpine` image with an `unless-stopped` restart policy. The EE Kanban static web server runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` under user `maynard`, managed by the `ee-kanban-web.service` systemd unit.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Docker & Samba Persistence

Because the root filesystem is read-only, enabling services requires writing inside the persistent base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures Docker and Samba are enabled across reboots despite the immutable root.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and `ee-kanban-web`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab entry |
| 4 | `enable_sandbox_services.yml` | Enable Docker/Samba via chroot, start services |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container on port 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba share, deploy Kanban web service |

### Systemd Unit: ee-kanban-web

The Kanban web server runs as a simple systemd service:

- **User:** `maynard`
- **WorkingDirectory:** `/srv/ee-workspace/web`
- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **Restart policy:** `always`
- **WantedBy:** `multi-user.target`

The playbook also deploys a Docker Compose-based Kanban stack from `/mnt/ssd/ee-kanban` via `docker compose up -d`.

### Drift Status

The node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative service entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB bridges often don't support it reliably. |
| **USB quirk** | A kernel flag that forces specific USB device behavior, used here to ensure reliable enumeration of the ASMedia bridge. |
| **systemd** | The init system and service manager for Linux; manages startup, dependencies, and restart policies for services. |
| **Samba (smbd)** | A free implementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows and other systems. |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points the system should mount at boot. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between defined (intended) state and detected (actual) state in infrastructure management. Zero drift means the system matches its declared configuration. |
| **overlayroot-chroot** | A command that enters the persistent base image's filesystem namespace, allowing writes that survive reboots despite the immutable overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:39 AM EST.*
