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

Because the root filesystem resets on reboot, enabling services requires writing into the overlay's persistent layer. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to run `systemctl enable` inside the chroot, ensuring Docker and Samba survive reboots:

```bash
overlayroot-chroot /bin/bash -c \
  'systemctl enable docker.service smbd.service'
```

### Deployed Services

| Service | Port | Mechanism |
|---------|------|-----------|
| Docker | — | `docker.io` package |
| Samba (`smbd`) | 445 | Native systemd |
| `ee-kanban-web` | 8088 | Python `http.server` |
| Nginx (container) | 8088 | `nginx:alpine` Docker |

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share (`[ee-workspace]`) at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit `ee-kanban-web.service` that serves static Kanban HTML on port 8088. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container on the same port (8088) as an alternative or test deployment.

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Persist Docker/Samba |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container test |

### Key Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | `ee-kanban-web` / Nginx | HTTP |
| 445 | Samba (`smbd`) | SMB/CIFS |
| 22 | SSH | Management |

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, serves from `/srv/ee-workspace/web`, and uses `Restart=always` for resilience. It is enabled via systemd and started by the deploy playbook's handler.

### Operational Notes

- **Reboot resets everything** on the root filesystem. Persistent state must live on `/mnt/ssd`.
- The `nofail` mount option on the SSD prevents boot hangs if the drive is absent.
- Docker containers should store their data volumes under `/mnt/ssd` to survive reboots.
- The node has no defined services in `profile_infra.yaml` — services are managed ad-hoc via playbooks rather than declared in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Debian mechanism that mounts a read-only base filesystem with a writable RAM overlay on top; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Faster than disk but non-persistent. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem (including mounting overlays). |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols used by Samba. |
| **fstab** | `/etc/fstab` — the system file that declares which storage devices mount where at boot. |
| **chroot** | Change root — temporarily alter the apparent root directory for a process, used here to write into the persistent overlay layer. |
| **drift** | The difference between declared (defined) configuration and actual (detected) system state. Zero drift means perfect alignment. |
| **quirk (USB)** | A kernel parameter that forces special handling for a specific USB device ID, often to fix enumeration or driver issues. |
| **systemd** | The init system and service manager on modern Linux; manages unit files that define how services start, stop, and restart. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:28 AM EST.*
