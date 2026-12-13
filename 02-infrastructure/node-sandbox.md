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

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry inside the read-only rootfs via `overlayroot-chroot`. A companion playbook, `fix_sandbox_usb_quirk.yml`, adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with this specific bridge chipset.

### Service Persistence on Read-Only Root

Because the root filesystem resets on reboot, enabling services requires writing into the overlay's persistent layer. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to run `systemctl enable` inside the chroot so that `docker` and `smbd` survive reboots:

```bash
overlayroot-chroot /bin/bash -c \
  'systemctl enable docker.service smbd.service'
```

### Deployed Services

| Service | Port | Mechanism |
|---------|------|-----------|
| `ee-kanban-web` | 8088 | systemd + Python HTTP |
| `nginx_sandbox` | 8088 | Docker container |
| `smbd` (Samba) | 445 | systemd, share: `ee-workspace` |

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` that serves static Kanban HTML via `python3 -m http.server` on port 8088. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` Docker container on the same host port, with a health-check loop that polls until HTTP 200 is returned.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config |
| 2 | `fix_sandbox_usb_quirk.yml` | USB quirk for ASMedia SSD |
| 3 | `setup_sandbox_ssd.yml` | Format & mount `/mnt/ssd` |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd persistently |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container (optional) |

### Ports

| Port | Protocol | Service |
|------|----------|---------|
| 8088 | TCP | Kanban web / Nginx |
| 445 | TCP | Samba (SMB) |

### Systemd Units

- **`ee-kanban-web.service`** — runs as user `maynard`, working directory `/srv/ee-workspace/web`, restart policy `always`, enabled at boot via `multi-user.target`.
- **`docker.service`** and **`smbd.service`** — enabled inside the overlayroot chroot to persist across reboots.

### Key Operational Notes

- All playbooks target `hosts: sandbox` with `become: true`.
- The `sandbox_nginx.yml` playbook delegates the health-check to `localhost` to avoid a loopback dependency on the Pi itself.
- Docker Compose projects (e.g., `ee-kanban`) live under `/mnt/ssd/` and are started with `docker compose up -d` from that path.
- The node has no defined services in `profile_infra.yaml` — services are managed entirely through playbooks, keeping the profile clean for a disposable node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that mounts a read-only root filesystem with a writable RAM-backed overlay on top. Changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Data is lost on power-off or reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem (e.g., mounting drivers, hooks). |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **chroot** | Change root — temporarily alter the apparent root directory for a process, used here to write into the persistent layer of overlayroot. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SMB / smbd** | Server Message Block protocol and its Linux daemon (`smbd`), used for file sharing over the network. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem, chosen here for the USB SSD. |
| **USB quirk** | A kernel parameter that forces specific behavior for a USB device (here, `u` = ignore UMS and use SCSI command layer). |
| **drift** | The difference between defined (desired) state and detected (actual) state in infrastructure-as-code. Zero drift = perfect alignment. |
| **systemd** | The init system and service manager for modern Linux; manages unit files that define how services start, stop, and restart. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:58 PM EST.*
