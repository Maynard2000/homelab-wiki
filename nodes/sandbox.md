# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `agx-orin` or `maynard-Z170N-Gaming-5`. Its defining feature is an **immutable root filesystem** backed by `overlayroot`—every reboot wipes all changes, making it ideal for disposable, reproducible experiments.

---

## Hardware & Identity

| Property | Value |
|----------|-------|
| Node | `sandbox` (`192.168.1.99`) |
| Model | Raspberry Pi 4 Model B Rev 1.5 |
| Architecture | aarch64 (ARM64) |
| CPU | Cortex-A72, 4 cores @ 1800 MHz |
| Network | eth0 @ 1000 Mb/s (`bcmgenet`) |
| Storage | 7.4G eMMC (`mmcblk0`) + zram0 |
| Probed | 2026-12-10T06:30:42Z |

**Key Constraint:** Always verify container images support `linux/arm64` before deploying here.

---

## Role in the Homelab

| Role | Purpose |
|------|---------|
| `staging-worker` | Pre-production testing ground |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable overlayroot node |

**Status:** Active, no drift detected. No services formally defined in `profile_infra.yaml`—this node operates as an ad-hoc experimentation target.

---

## Immutable Root

The `sandbox-immutable.yml` playbook configures the node's root filesystem as a **tmpfs overlay**, meaning all writes go to RAM and are discarded on reboot. This makes the node self-healing and ideal for testing.

**How it works:**

- **Package:** `overlayroot` (installed via apt)
- **Config:** `/etc/overlayroot.conf` sets `overlayroot="tmpfs:size=1536m"`
- **Initramfs:** Rebuilt with `update-initramfs -u` so the overlay hook activates at boot
- **To update base OS:** Run with `-e overlay_mode=disabled`, reboot, patch, then re-enable

**Persisting changes across reboots** requires writing inside the overlay's base layer using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This is how `enable_sandbox_services.yml` ensures Docker and Samba survive reboots.

---

## Persistent Storage: USB SSD

Because the root filesystem is ephemeral, persistent data lives on a USB-attached SSD mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles this:

| Step | Detail |
|------|--------|
| Format | `/dev/sda1` → ext4, label `ee-ssd`, `nodiscard` |
| Mount | `/mnt/ssd` with `defaults,noatime,nofail` |
| Persist | fstab entry written via `overlayroot-chroot` |

A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to ensure the ASMedia USB bridge is recognized reliably, followed by an automatic reboot.

---

## Deployed Services

### Docker & Samba (`enable_sandbox_services.yml`)

Enables `docker.service` and `smbd.service` inside the persistent base layer, then starts them immediately. Docker is used for container experiments; Samba provides file sharing.

### EE Kanban Workspace (`deploy_ee_kanban_sandbox.yml`)

Deploys an authenticated Samba share and a static web server for Kanban board HTML:

- **Samba share:** `[ee-workspace]` at `/srv/ee-workspace`, writable by user `maynard` only
- **Web server:** systemd unit `ee-kanban-web.service` running `python3 -m http.server 8088` from `/srv/ee-workspace/web`
- **Port:** `8088` (HTTP)

### Nginx Container (`sandbox_nginx.yml`)

A lightweight Nginx test deployment:

- **Image:** `nginx:alpine` (ARM64-compatible)
- **Container name:** `nginx_sandbox`
- **Port mapping:** host `8088` → container `80`
- **Restart policy:** `unless-stopped`
- **Verification:** Ansible polls `http://192.168.1.99:8088` until HTTP 200 (10 retries, 2s delay)

### EE Kanban via Docker Compose (`enable_sandbox_services.yml`)

After Docker is enabled, the playbook runs `docker compose up -d` from `/mnt/ssd/ee-kanban` to launch the Kanban stack as containers on the persistent SSD.

---

## Playbook Inventory

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | USB quirk + reboot |
| `enable_sandbox_services.yml` | Docker, Samba, Kanban compose |
| `deploy_ee_kanban_sandbox.yml` | Samba share + web service |
| `sandbox_nginx.yml` | Nginx container test |

---

## Data Flow Summary

```
USB SSD (/mnt/ssd) ──► Docker Compose stacks (ee-kanban)
                     ──► Persistent project files
eMMC (root)         ──► tmpfs overlay (wiped on reboot)
                     ──► Base OS + overlayroot-chroot edits
Network (eth0)      ──► :8088 HTTP (Nginx or Kanban web)
                     ──► Samba (smbd) file share
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **CI** | Continuous Integration | Sandbox validates configs before production promotion |
| **IaC** | Infrastructure as Code | All sandbox configs are Ansible playbooks in `homelab-iac` |
| **SSD** | Solid-State Drive | USB SSD provides persistent storage on an otherwise ephemeral node |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard 7.4G flash storage (base OS lives here) |
| **tmpfs** | Temporary File System | RAM-backed filesystem used by overlayroot for writable layer |
| **fstab** | File System Table | `/etc/fstab` defines mounts at boot; must be persisted via `overlayroot-chroot` |
| **HTTP** | HyperText Transfer Protocol | Web serving on port 8088 for Kanban and Nginx tests |
| **NUMA** | Non-Uniform Memory Access | Listed in CPU topology; Pi 4 has two NUMA nodes (limited relevance) |
| **ARM64** | 64-bit ARM Architecture | All container images must support `linux/arm64` on this node |
| **SMB** | Server Message Block | Protocol used by Samba (`smbd`) for file sharing |
| **ext4** | Fourth Extended Filesystem | File system format applied to the USB SSD |
| **initramfs** | Initial RAM Filesystem | Must be rebuilt after overlayroot install so the hook activates at boot |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:32 PM EST.*
