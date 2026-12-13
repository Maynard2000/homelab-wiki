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

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with this bridge chipset.

### Service Persistence Workaround

Because the root filesystem resets on reboot, services that must survive reboots are enabled inside the persistent overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the base image layer so they persist across reboots.

### Deployed Services

| Service | Port | Mechanism |
|---------|------|-----------|
| Docker | — | `docker.io` package |
| Samba (`smbd`) | 445 | Authenticated share |
| EE Kanban Web | 8088 | systemd + Python HTTP |
| Nginx (container) | 8088 | Docker `nginx:alpine` |

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` that runs a static file server on port 8088. The `sandbox_nginx.yml` playbook deploys an Nginx Alpine container on the same port via Docker with a health-check verification loop.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Persist Docker & Samba |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container + verify |

### Key Ports

| Port | Protocol | Service |
|------|----------|---------|
| 445 | SMB/CIFS | Samba file share |
| 8088 | HTTP | Kanban web / Nginx |

### Systemd Units

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, user `maynard`, `Restart=always`, enabled via `multi-user.target`.
- **`docker.service`** and **`smbd.service`** — enabled persistently through `overlayroot-chroot`.

### Operational Notes

- All playbooks target `hosts: sandbox` with `become: true`.
- The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to write systemd enable state into the persistent layer, then starts services immediately in the active overlay.
- The Nginx deployment includes a retry loop (10 attempts, 2s delay) verifying HTTP 200 on port 8088 before reporting success.
- User `maynard` is added to the `docker` group for container management without root.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that mounts a read-only root filesystem with a writable RAM overlay on top; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM); data is lost on power-off. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem (e.g., mounting drivers, hooks). |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols used by Samba. |
| **Samba (`smbd`)** | A free reimplementation of SMB protocols allowing Linux to share files/printers with Windows, macOS, and other Linux hosts. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files for services, mounts, and timers. |
| **fstab** | `/etc/fstab` — a configuration file listing filesystems to mount at boot. |
| **USB quirk** | A kernel flag that forces a workaround for a specific USB device's non-standard behavior (here, `174c:55aa` is an ASMedia SATA bridge). |
| **drift** | The difference between *defined* (desired) state and *detected* (actual) state in infrastructure-as-code. Zero drift means the node matches its declared configuration. |
| **Ansible playbook** | A YAML file describing a set of tasks to execute on target hosts; the unit of automation in this homelab. |
| **`overlayroot-chroot`** | A helper that enters the persistent base-image layer (bypassing the active overlay) so writes survive reboots. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:11 AM EST.*
