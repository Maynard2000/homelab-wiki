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

A USB quirk fix (`fix_sandbox_usb_quirk.yml`) adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to ensure reliable device enumeration.

### Services & Workloads

| Service | Port | Mechanism |
|---------|------|-----------|
| Docker | — | `docker.io` package |
| Samba (smbd) | 445 | Authenticated share |
| EE Kanban Web | 8088 | systemd + Python HTTP |
| Nginx (container) | 8088 | Docker `nginx:alpine` |

The `enable_sandbox_services.yml` playbook enables Docker and Samba inside the read-only rootfs using `overlayroot-chroot`, then starts them. The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, mask `0664`/`0775`) and deploys a static web server via systemd unit `ee-kanban-web.service` on port 8088.

The `sandbox_nginx.yml` playbook deploys an Nginx Alpine container on port 8088 with health-check verification (10 retries, 2s delay).

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot |
| 4 | `enable_sandbox_services.yml` | Docker + Samba |
| 5 | `deploy_ee_kanban_sandbox.yml` | Kanban web + Samba share |
| 6 | `sandbox_nginx.yml` | Nginx container |

### Key Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | EE Kanban / Nginx | HTTP |
| 445 | Samba (smbd) | SMB |

### Systemd Units

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, user `maynard`, `Restart=always`, `WantedBy=multi-user.target`.
- **Docker & smbd** — enabled via `overlayroot-chroot` so they persist across reboots within the overlay layer.

### Operational Notes

- All playbooks target `hosts: sandbox` with `become: true`.
- The `overlayroot-chroot` pattern is used whenever persistent system changes (fstab, systemctl enable) must survive the immutable rootfs cycle.
- Docker Compose projects live under `/mnt/ssd/ee-kanban` for persistence.
- The node has no defined services in `profile_infra.yaml` — services are managed entirely through playbooks rather than the infra profile registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Debian mechanism that mounts a read-only base filesystem with a writable RAM (tmpfs) overlay on top; all writes are lost on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Fast but non-persistent. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SMB / smbd** | Server Message Block protocol; `smbd` is the Samba daemon providing file-sharing services. |
| **fstab** | `/etc/fstab` — system file listing filesystems to mount at boot. |
| **USB quirk** | A kernel parameter that overrides default USB device behavior (here, forcing the `u` flag for reliable operation). |
| **drift** | The difference between defined (desired) state and detected (actual) state in infrastructure. |
| **systemd unit** | A service configuration file managed by systemd, the init system on modern Linux. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **nofail** | Mount option that prevents boot failure if the device is absent. |
| **noatime** | Mount option that skips updating file access timestamps, reducing writes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:36 AM EST.*
