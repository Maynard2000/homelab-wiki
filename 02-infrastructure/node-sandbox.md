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

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. Mount options are `defaults,noatime,nofail` to avoid unnecessary wear and prevent boot hangs if the drive is absent.

A companion playbook, `fix_sandbox_usb_quirk.yml`, adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with this specific ASMedia bridge, then reboots to apply.

### Services Enabled on Sandbox

The `enable_sandbox_services.yml` playbook enables **Docker** and **Samba (smbd)** inside the overlay rootfs using `overlayroot-chroot`, then starts both services. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Deployed Workloads

| Service | Port | Mechanism |
|---------|------|-----------|
| `ee-kanban-web` | 8088 | systemd + Python HTTP |
| `nginx_sandbox` | 8088 | Docker (nginx:alpine) |
| Samba (`smbd`) | 445 | Native, auth for maynard |

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from the workspace web directory.

The `sandbox_nginx.yml` playbook deploys an Nginx Alpine container on port 8088→80 with a health-check loop verifying HTTP 200 before reporting success.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Docker, Samba, Kanban |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + web unit |
| 6 | `sandbox_nginx.yml` | Nginx container test |

### Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | ee-kanban-web / nginx | HTTP |
| 445 | smbd (Samba) | SMB/CIFS |

### Systemd Units

- **`ee-kanban-web.service`** — runs as user `maynard`, working directory `/srv/ee-workspace/web`, restart policy `always`, enabled at `multi-user.target`.
- **Docker** and **smbd** — enabled via `overlayroot-chroot` so they persist across reboots within the overlay layer.

### Key Operational Notes

- All rootfs modifications require `overlayroot-chroot` to persist in the base image layer.
- The node has no defined services in `profile_infra.yaml` — workloads are ephemeral by design.
- Drift status is **none**; defined and detected states match.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that mounts a read-only root filesystem with a writable RAM-based overlay on top; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM); data is lost on power-off. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols used by Samba. |
| **smbd** | The Samba daemon that handles file and print sharing over SMB. |
| **fstab** | `/etc/fstab` — system file listing filesystems to mount at boot. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **ASMedia** | A chipset manufacturer; here refers to the USB-to-SATA bridge on the SSD enclosure. |
| **USB quirk** | A kernel flag that works around hardware-specific bugs in device enumeration or behavior. |
| **drift** | The difference between declared (defined) configuration and actual (detected) system state. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML manifest. |
| **nofail** | A mount option that prevents boot failure if the device is unavailable. |
| **noatime** | A mount option that skips updating file access timestamps, reducing write wear. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:54 AM EST.*
