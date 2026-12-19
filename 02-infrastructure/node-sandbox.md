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
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlayroot-chroot |

> **Note:** Both Nginx and EE Kanban web bind to port 8088 — they are mutually exclusive and should not run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only, no guest access
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Docker & Container Management

Docker is enabled inside the read-only rootfs using `overlayroot-chroot`, which writes systemd enablement into the persistent base layer. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Commands

```bash
# Apply immutable root config
ansible-playbook sandbox-immutable.yml

# Format and persist SSD
ansible-playbook setup_sandbox_ssd.yml

# Fix USB enumeration issue
ansible-playbook fix_sandbox_usb_quirk.yml

# Enable services in persistent layer
ansible-playbook enable_sandbox_services.yml

# Deploy Nginx container
ansible-playbook sandbox_nginx.yml

# Deploy Kanban + Samba
ansible-playbook deploy_ee_kanban_sandbox.yml
```

### overlayroot-chroot Pattern

Because the root is read-only, any change that must survive reboots (fstab entries, systemd enablement) is written through `overlayroot-chroot /bin/bash -c '...'`. This enters the persistent base layer beneath the overlay, ensuring changes persist across reboots.

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and the node is active. No services are formally registered in the node YAML's service list, indicating services are managed at the playbook level rather than tracked in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem that loses all data on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling garbage collection |
| **USB quirk** | A kernel flag that overrides default USB device behavior to fix enumeration or compatibility issues |
| **fstab** | Filesystem table — `/etc/fstab` lists devices and mount points for automatic mounting at boot |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **Samba (smbd)** | A service that provides file sharing over SMB/CIFS protocol, compatible with Windows |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via YAML files |
| **Drift** | The difference between defined (intended) state and detected (actual) state in infrastructure |
| **Ansible playbook** | A YAML file containing ordered tasks that automate configuration management |
| **overlayroot-chroot** | A command that enters the persistent base layer beneath the overlay, allowing writes that survive reboots |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:59 AM EST.*
