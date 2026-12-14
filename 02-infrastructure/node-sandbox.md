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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes must be written into the **base image** using `overlayroot-chroot`. This command drops you into a shell that operates on the underlying read-only rootfs rather than the ephemeral overlay. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this technique to persist `fstab` entries and `systemctl enable` calls.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | `8088` → `80` | Docker container |
| EE Kanban Web | `8088` | systemd + Python http.server |
| Samba (`smbd`) | standard | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

> **Note:** Both Nginx and EE Kanban bind host port `8088`. Only one can be active at a time; they serve different purposes (reverse proxy vs. static Kanban HTML).

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. Access is guest-denied (`guest ok = no`), and file masks enforce group-writable permissions (`0664` / `0775`).

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Commands

```bash
# Apply immutable root config
ansible-playbook sandbox-immutable.yml

# Format and persist SSD
ansible-playbook setup_sandbox_ssd.yml

# Fix USB enumeration quirk (triggers reboot)
ansible-playbook fix_sandbox_usb_quirk.yml

# Enable services inside base image
ansible-playbook enable_sandbox_services.yml

# Deploy Nginx container
ansible-playbook sandbox_nginx.yml

# Deploy Kanban + Samba
ansible-playbook deploy_ee_kanban_sandbox.yml
```

### systemd Unit: `ee-kanban-web`

The Kanban web server runs as a simple Python HTTP server under user `maynard`, serving from `/srv/ee-workspace/web` on port `8088`. It uses `Restart=always` for resilience and is enabled via `systemctl` after a daemon-reload triggered by the Ansible handler.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected reality, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list, reflecting the ephemeral nature of the root filesystem.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, resetting changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Samba / smbd** | A free reimplementation of SMB/CIFS networking, allowing Linux to share files with Windows and other systems. |
| **Nginx** | A high-performance web server and reverse proxy. |
| **Docker** | A platform for running applications in isolated containers. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **`overlayroot-chroot`** | A command that enters the underlying base filesystem beneath the overlay, allowing persistent edits. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:15 PM EST.*
