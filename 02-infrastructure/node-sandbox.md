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

A USB quirk fix (`fix_sandbox_usb_quirk.yml`) appends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to ensure reliable device enumeration, followed by an automatic reboot.

### Services & Containers

| Service | Port | Mechanism |
|---------|------|-----------|
| Docker | — | `systemctl enable docker` |
| Samba (smbd) | 445 | Authenticated share |
| EE Kanban Web | 8088 | systemd + python3 |
| Nginx (container) | 8088 | Docker `nginx:alpine` |

The `enable_sandbox_services.yml` playbook enables Docker and Samba inside the read-only rootfs using `overlayroot-chroot`, then starts them. The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user: `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` that runs a Python HTTP server on port **8088**.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container mapped to host port **8088** with a health-check loop verifying HTTP 200 before reporting success.

---

## Deployment & Wiring

### Playbook Execution Order

1. **`fix_sandbox_usb_quirk.yml`** — kernel quirk + reboot
2. **`sandbox-immutable.yml`** — overlayroot + initramfs rebuild
3. **`setup_sandbox_ssd.yml`** — format, mount, persist fstab
4. **`enable_sandbox_services.yml`** — Docker & Samba enabled
5. **`deploy_ee_kanban_sandbox.yml`** — Samba share + Kanban web
6. **`sandbox_nginx.yml`** — Nginx container + verification

### Key Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | Kanban / Nginx | HTTP |
| 445 | Samba | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, user `maynard`, restart policy `always`, enabled at boot.
- **Docker** and **smbd** — enabled via `overlayroot-chroot` to persist across reboots within the base image layer.

### Operational Notes

- All playbooks target `hosts: sandbox` with `become: true`.
- The `overlayroot-chroot` pattern is used whenever a change must persist in the base image (fstab entries, systemctl enable).
- The node has no defined services in its profile YAML — services are deployed ad-hoc via playbooks rather than declared in the inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **overlayroot** | A Linux mechanism that layers a writable RAM overlay on top of a read-only root filesystem; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM); data is lost on power-off. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **SMB / smbd** | Server Message Block protocol / its Linux daemon — enables file sharing over the network. |
| **fstab** | `/etc/fstab` — system file listing filesystems to mount at boot. |
| **drift** | Divergence between declared configuration (intent) and actual machine state (reality). |
| **quirk (USB)** | A kernel-level workaround for hardware that doesn't behave per spec without special flags. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **systemd unit** | A service definition file telling systemd how to start/stop/enable a program. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:32 AM EST.*
