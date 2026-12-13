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

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. Mount options are `defaults,noatime,nofail`.

A separate `fix_sandbox_usb_quirk.yml` playbook adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with the ASMedia bridge, followed by an automatic reboot.

### Services & Containers

| Service | Port | Mechanism |
|---------|------|-----------|
| Docker | — | `systemctl enable docker` |
| Samba (smbd) | 445 | Authenticated share |
| ee-kanban-web | 8088 | systemd + Python HTTP |
| nginx_sandbox | 8088→80 | Docker container |

The `enable_sandbox_services.yml` playbook enables Docker and Samba inside the read-only rootfs using `overlayroot-chroot`, then starts them. The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` running a Python static file server on port **8088**.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` Docker container mapped `8088:80`, adds user `maynard` to the `docker` group, and verifies HTTP 200 response with retries.

---

## Deployment & Wiring

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — kernel quirk for USB SSD detection
2. **`setup_sandbox_ssd.yml`** — format, mount, persist `/mnt/ssd`
3. **`sandbox-immutable.yml`** — enable overlayroot, rebuild initramfs
4. **`enable_sandbox_services.yml`** — Docker + Samba via overlayroot-chroot
5. **`deploy_ee_kanban_sandbox.yml`** — Samba share + Kanban web service
6. **`sandbox_nginx.yml`** — Nginx container deployment

### Key Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | ee-kanban-web / nginx | HTTP |
| 445 | smbd (Samba) | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, user `maynard`, `Restart=always`, enabled at boot.
- **Docker** and **smbd** — enabled via `overlayroot-chroot` so they persist across reboots within the overlay layer.

### Operational Notes

Because the root filesystem resets on every reboot, any manual changes (apt installs, config edits) are lost. All persistent configuration must either live on `/mnt/ssd` or be codified in Ansible playbooks that run at provisioning time. The `overlayroot-chroot` command is the mechanism for writing to the base image layer when permanent changes are needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **overlayroot** | A Linux mechanism that layers a writable RAM overlay on top of a read-only root filesystem; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in RAM — fast but volatile (lost on power-off). |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded at boot to prepare the real root filesystem (e.g., mounting, hooks). |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that test and ship code changes. |
| **SMB / smbd** | Server Message Block protocol / its daemon — enables file sharing between machines on a network. |
| **fstab** | `/etc/fstab` — a system file listing filesystems to mount at boot. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **USB quirk** | A kernel flag that works around hardware-specific bugs in USB device enumeration or behavior. |
| **drift** | The difference between declared (defined) configuration and actual (detected) system state. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Ansible playbook** | A YAML file defining ordered automation tasks to configure or deploy software. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:11 AM EST.*
