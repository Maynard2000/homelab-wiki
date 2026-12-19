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
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

The Nginx container maps host port `8088` to container port `80` with an `unless-stopped` restart policy. The EE Kanban static web server runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` under user `maynard`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Working Inside the Immutable Root

Because the root is read-only, persistent system changes (enabling services, writing fstab entries) must be applied inside the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to write fstab entries and enable services that survive reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via the fstab entry persisted in the base image.
4. **Docker** and **smbd** start (enabled in base image via `overlayroot-chroot`).
5. **ee-kanban-web** serves static HTML on port 8088.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab in base |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start ee-kanban |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container on port 8088 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba + Kanban web service |

### Drift Status

The node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list, though Docker containers and systemd units run at runtime.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code |
| **tmpfs** | Temporary File System — a RAM-backed filesystem; contents are lost on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use; disabled here (`nodiscard`) because USB enclosures may not support it reliably |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = ignore UAS driver, use standard USB mass storage) |
| **systemd** | The init system and service manager used by Debian and most modern Linux distributions |
| **Samba / smbd** | A service that provides file sharing over the SMB/CIFS protocol, allowing Linux nodes to share files with Windows and other systems |
| **fstab** | `/etc/fstab` — a configuration file listing filesystems to mount at boot |
| **drift** | The difference between defined (intended) state and detected (actual) state in the homelab inventory |
| **Docker** | A platform for running applications in isolated containers |
| **Nginx** | A high-performance web server and reverse proxy, here run as a lightweight Alpine container |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH |
| **overlayroot-chroot** | A command that enters the *base* (read-only) filesystem image so persistent changes can be written before the next reboot |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:09 AM EST.*
