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

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with this specific bridge chipset.

### Docker & Samba Services

Because the root filesystem is read-only, services that need to persist their enabled state must be configured inside the overlay's chroot. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service`, then starts both services in the live session.

### Kanban Workspace

The `deploy_ee_kanban_sandbox.yml` playbook provisions an authenticated Samba share at `/srv/ee-workspace` (user: `maynard`, no guest access) and deploys a static web server via a systemd unit `ee-kanban-web.service` serving Kanban HTML on port **8088**. The `enable_sandbox_services.yml` playbook also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox`, mapping host port **8088** to container port 80. It verifies HTTP 200 response with retries before reporting success.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Docker, Samba, Kanban |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + web service |
| 6 | `sandbox_nginx.yml` | Nginx container (optional) |

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| `ee-kanban-web` | 8088 | HTTP |
| `nginx_sandbox` | 8088 | HTTP |
| Samba (`smbd`) | 445 | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — Python 3 HTTP server on port 8088, runs as user `maynard`, working directory `/srv/ee-workspace/web`, restart policy `always`.
- **`docker.service`** — Standard Docker daemon, enabled via `overlayroot-chroot`.
- **`smbd.service`** — Samba daemon, enabled via `overlayroot-chroot`.

### Key Operational Notes

- All rootfs changes vanish on reboot. Persistent state must live on `/mnt/ssd`.
- Use `overlayroot-chroot /bin/bash -c '...'` to modify base-image files (fstab, systemd enables).
- The USB quirk in `cmdline.txt` is on the boot partition (not the overlay), so it survives reboots.
- Port 8088 is shared between the Kanban web server and Nginx container — only one should run at a time.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Debian/Ubuntu mechanism that mounts a read-only root filesystem with a writable RAM (tmpfs) or disk overlay on top. Changes to the overlay are lost on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Data is lost on power-off or reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem (e.g., mounting drivers, hooks). |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SMB / smbd** | Server Message Block — a network file-sharing protocol. `smbd` is the Samba daemon that serves SMB shares. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **USB quirk** | A kernel parameter that forces specific behavior (e.g., ignoring UAS, using `u` flag for USB storage) for a device matching a vendor:product ID. |
| **ASMedia 174c:55aa** | A USB-to-SATA bridge chipset commonly found in external SSD enclosures; requires a quirk on some Raspberry Pi kernels. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML manifest. |
| **Drift** | The difference between *defined* state (what IaC says should be) and *detected* state (what the machine actually reports). Zero drift = perfect alignment. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative, version-controlled configuration files rather than manual setup. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:37 PM EST.*
