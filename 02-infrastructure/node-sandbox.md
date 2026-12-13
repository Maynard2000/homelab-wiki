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

A USB quirk fix (`fix_sandbox_usb_quirk.yml`) adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to ensure reliable device enumeration after reboot.

### Services & Containers

Because the root filesystem is read-only, services that need to persist across reboots are enabled inside the overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

The `enable_sandbox_services.yml` playbook enables Docker and Samba, then starts an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`.

### Samba & Kanban Web

The `deploy_ee_kanban_sandbox.yml` playbook configures:

- **Samba share** `[ee-workspace]` at `/srv/ee-workspace`, authenticated as user `maynard`, writable with `0664`/`0775` masks.
- **Static web server** via systemd unit `ee-kanban-web.service`, running `python3 -m http.server` on port **8088** from `/srv/ee-workspace/web`.

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox`, mapping host port **8088** to container port **80**. It verifies HTTP 200 response with retries before reporting success.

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
| 6 | `sandbox_nginx.yml` | Nginx container (alt. test) |

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| `ee-kanban-web` | 8088 | HTTP |
| `nginx_sandbox` | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|------|------|---------|
| `ee-kanban-web.service` | `simple` | `network.target` |
| `docker.service` | system | enabled via overlay |
| `smbd.service` | system | enabled via overlay |

The `ee-kanban-web` unit runs as user `maynard`, uses `Restart=always`, and is wired to `multi-user.target`. Handlers reload systemd and restart the service on change.

### Key Operational Notes

- **Reboot resets everything** on the root filesystem. Persistent state must live on `/mnt/ssd`.
- **overlayroot-chroot** is the escape hatch for modifying base-image files (fstab, systemd enables) without disabling the overlay at runtime.
- **No drift** is reported — defined roles match detected roles exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Linux mechanism that mounts a read-only root filesystem with a writable RAM-backed overlay on top; changes vanish on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM). Data is lost on power-off or reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem (e.g., activating overlayroot). |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem used here for the USB SSD. |
| **SMB / Samba** | Server Message Block protocol; Samba is the open-source implementation allowing Linux to share files over the network. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **drift** | The difference between declared (defined) configuration and actual (detected) system state. Zero drift means perfect alignment. |
| **systemd unit** | A service file managed by systemd, the init system on modern Linux. Units define how daemons start, stop, and restart. |
| **USB quirk** | A kernel flag that overrides default USB device behavior — here forcing the ASMedia bridge to use the `usb-storage` driver instead of UAS. |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot, specifying device, mount point, type, and options. |
| **nofail** | An fstab mount option meaning "don't panic if this device is missing" — critical for removable USB storage. |
| **noatime** | An fstab option that skips updating file access timestamps, reducing write overhead on SSDs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:57 PM EST.*
