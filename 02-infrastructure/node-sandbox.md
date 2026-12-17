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
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port **8088**. Only one can be active at a time; they serve different purposes (reverse-proxy vs. static file server).

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Docker Workloads

Docker is enabled inside the overlay via `overlayroot-chroot` so the service unit persists across reboots. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped` and verifies HTTP 200 on port 8088. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook → tmpfs overlay mounted over read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `/boot/firmware/cmdline.txt` → ASMedia SSD enumerated reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### Key Deployment Commands

```bash
# Apply immutable root config
ansible-playbook sandbox-immutable.yml

# Format and persist USB SSD
ansible-playbook setup_sandbox_ssd.yml

# Fix USB enumeration quirk (reboots automatically)
ansible-playbook fix_sandbox_usb_quirk.yml

# Enable Docker & Samba inside overlay
ansible-playbook enable_sandbox_services.yml

# Deploy Nginx container
ansible-playbook sandbox_nginx.yml

# Deploy Kanban Samba + web
ansible-playbook deploy_ee_kanban_sandbox.yml
```

### Persisting Changes to the Base Image

Because the root is ephemeral, any permanent change (new packages, fstab entries, systemd units) must be written into the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes into the read-only base layer so the change survives reboots.

### Drift Status

The node YAML reports **zero drift** — all three defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks rather than the node profile).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (tmpfs or disk) on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains the tools and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. Reliable and widely supported. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often used over USB where TRIM isn't reliably supported. |
| **USB quirk** | A kernel-level workaround for hardware that doesn't enumerate or behave correctly with default USB drivers. Applied via `usb-storage.quirks=VID:PID:flag`. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol. `smbd` is the daemon that serves SMB shares on Linux. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **systemd unit** | A configuration file that tells systemd how to start, stop, and manage a service or process. |
| **drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the system matches its intended configuration exactly. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:51 PM EST.*
