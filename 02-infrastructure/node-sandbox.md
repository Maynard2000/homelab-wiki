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

A USB quirk fix (`fix_sandbox_usb_quirk.yml`) adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to ensure reliable device enumeration, followed by an automatic reboot.

### Services & Containers

| Service | Port | Mechanism |
|---------|------|-----------|
| Docker | — | Enabled via `overlayroot-chroot` |
| Samba (smbd) | 445 | Authenticated share for `maynard` |
| ee-kanban-web | 8088 | Python `http.server` systemd unit |
| Nginx (container) | 8088→80 | Docker `nginx:alpine` |

The `enable_sandbox_services.yml` playbook enables Docker and Samba inside the read-only rootfs using `overlayroot-chroot`, then starts them and launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` serving static HTML on port 8088.

The `sandbox_nginx.yml` playbook deploys an Nginx Alpine container on port 8088 with health-check verification (HTTP 200 within 10 retries).

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Docker, Samba, Compose |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container + verify |

### Key Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | ee-kanban-web / Nginx | HTTP |
| 445 | Samba (smbd) | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` as user `maynard` from `/srv/ee-workspace/web`, with `Restart=always`.
- **Docker & smbd** — standard system units enabled via `overlayroot-chroot` to persist across reboots within the overlay.

### Operational Notes

Because the root filesystem resets on every reboot, any manual changes (apt installs, config edits) are lost. All persistent state must live on `/mnt/ssd`. Service enablement requires the `overlayroot-chroot` pattern to write into the underlying base image layer. The node has no defined services in its profile YAML — services are deployed ad-hoc via playbooks rather than declared in the inventory, keeping the node profile clean and drift-free.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that layers a writable tmpfs overlay on top of a read-only root filesystem; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in RAM — fast but volatile (data lost on power-off). |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to mount the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that test and ship code changes. |
| **drift** | Divergence between declared configuration (intent) and actual machine state (reality). |
| **SMB / smbd** | Server Message Block protocol and its Linux daemon — enables file sharing over the network. |
| **fstab** | `/etc/fstab` — system file listing filesystems to mount at boot. |
| **USB quirk** | A kernel flag that overrides default USB device behavior (here, forcing the `u` "ignore UAS" flag for reliability). |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML manifest. |
| **overlayroot-chroot** | A command that enters the underlying (read-only) root filesystem so you can make persistent changes despite the overlay. |
| **noatime** | Mount option that skips updating file access timestamps — reduces write overhead. |
| **nofail** | Mount option that prevents boot failure if the device is absent. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:31 AM EST.*
