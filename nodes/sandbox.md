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
- **To update base OS:** Run the playbook with `-e overlay_mode=disabled`, reboot, patch, then re-enable

**Persisting changes across reboots** requires writing into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used by `enable_sandbox_services.yml` to make Docker and Samba survive reboots.

---

## Persistent Storage: USB SSD

Because the root filesystem is ephemeral, `sandbox` uses an external USB SSD for data that must persist. The `setup_sandbox_ssd.yml` playbook handles this:

| Step | Detail |
|------|--------|
| Device | `/dev/sda1` |
| Filesystem | ext4, label `ee-ssd`, `nodiscard` |
| Mount point | `/mnt/ssd` |
| fstab entry | `LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2` |
| Persistence | Written into base image via `overlayroot-chroot` |

A companion playbook, `fix_sandbox_usb_quirk.yml`, adds a kernel USB quirk (`usb-storage.quirks=174c:55aa:u`) to `/boot/firmware/cmdline.txt` to ensure the ASMedia USB bridge is recognized reliably, then reboots to apply.

---

## Deployed Services

### Docker & Samba (`enable_sandbox_services.yml`)

Enables and starts two core services inside the overlay:

- **Docker** (`docker.service`) — container runtime for prototyping workloads
- **Samba** (`smbd.service`) — file sharing for workspace access

Both are persisted into the base image via `overlayroot-chroot` so they auto-start after reboot.

### EE Kanban Web Server (`deploy_ee_kanban_sandbox.yml`)

Deploys a lightweight static web server for Kanban board HTML:

- **Workspace:** `/srv/ee-workspace` (Samba share, user `maynard`, writable)
- **Web server:** Python 3 `http.server` on port **8088**
- **Systemd unit:** `ee-kanban-web.service` (runs as `maynard`, auto-restart)
- **Samba share:** `[ee-workspace]` with `force user = maynard`, masks `0664`/`0775`

### Nginx Container (`sandbox_nginx.yml`)

A test deployment of Nginx via Docker:

- **Image:** `nginx:alpine`
- **Container name:** `nginx_sandbox`
- **Port mapping:** host `8088` → container `80`
- **Restart policy:** `unless-stopped`
- **Verification:** Ansible polls `http://<host>:8088` until HTTP 200 (10 retries, 2s delay)

> **Note:** Both the Kanban web server and Nginx container use port 8088—they cannot run simultaneously. The Nginx deployment is a prototyping exercise; the Kanban server is the active service.

### EE Kanban via Docker Compose (`enable_sandbox_services.yml`)

After Docker is enabled, the playbook also runs `docker compose up -d` from `/mnt/ssd/ee-kanban`, launching the Kanban stack as a containerized service on the persistent SSD.

---

## Ansible Playbook Map

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker, Samba, Kanban |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Nginx container test deploy |

All playbooks target `hosts: sandbox` with `become: true` (root). The inventory uses SSH connection (`ansible_connection: ssh`)—never `local`.

---

## Data Flow Summary

1. **Boot** → initramfs activates overlayroot → root is tmpfs (1536 MB)
2. **Mount** → `/mnt/ssd` mounts from USB SSD (persisted in base fstab)
3. **Services start** → Docker, Samba auto-start (enabled in base image)
4. **Kanban** → `docker compose up -d` from `/mnt/ssd/ee-kanban`
5. **Access** → Samba share at `\\192.168.1.99\ee-workspace`, web at `:8088`
6. **Reboot** → all root changes wiped; SSD data and base-image services survive

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | All sandbox configs are declarative Ansible playbooks in `~/homelab-iac`, not manual changes |
| **CI/CD** | Continuous Integration / Continuous Delivery | Sandbox serves as a CI validation target before promoting to production nodes |
| **SSD** | Solid-State Drive | External USB SSD provides persistent storage on an otherwise ephemeral node |
| **eMMC** | embedded MultiMediaCard | The Pi 4's onboard 7.4G flash storage—too small and wiped on reboot for real data |
| **tmpfs** | Temporary File System | RAM-backed filesystem used by overlayroot; fast but volatile |
| **fstab** | Filesystem Table | Linux config (`/etc/fstab`) that defines which devices

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:01 AM EST.*
