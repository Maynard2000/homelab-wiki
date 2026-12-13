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

The `enable_sandbox_services.yml` playbook enables Docker and Samba inside the read-only rootfs using `overlayroot-chroot`, then starts them. Docker Compose is used to launch an `ee-kanban` stack from `/mnt/ssd/ee-kanban`.

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard`) and creates a systemd unit `ee-kanban-web.service` that runs a Python HTTP server on port **8088**.

The `sandbox_nginx.yml` playbook deploys an Nginx Alpine container (`nginx_sandbox`) with host port **8088** mapped to container port 80, verifying HTTP 200 response post-deploy.

### Key Ports

| Service | Port | Protocol |
|---------|------|----------|
| ee-kanban-web | 8088 | HTTP |
| nginx_sandbox | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

---

## Deployment & Wiring

### Playbook Execution Order

| Order | Playbook | Purpose |
|-------|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `sandbox-immutable.yml` | Overlayroot + initramfs |
| 3 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 4 | `enable_sandbox_services.yml` | Docker, Samba, Kanban |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + web service |
| 6 | `sandbox_nginx.yml` | Nginx container (alt) |

### Systemd Units

| Unit | Trigger | Action |
|------|---------|--------|
| `ee-kanban-web.service` | `network.target` | Python HTTP on 8088 |
| `docker.service` | enabled via overlayroot-chroot | Container runtime |
| `smbd.service` | enabled via overlayroot-chroot | File sharing |

### Operational Notes

- All persistent state must live under `/mnt/ssd` — anything written to `/` vanishes on reboot.
- Use `overlayroot-chroot /bin/bash -c '...'` to modify base-image files (fstab, systemd enables).
- The node has no defined services in its profile YAML (`services: defined: []`), meaning service state is managed entirely through playbooks rather than persistent profile declarations.
- Tailscale route advertisement is handled at the router level (`harden-tailscale-router.yml`), not on this node directly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **overlayroot** | A Linux mechanism that layers a writable RAM overlay on top of a read-only root filesystem; changes disappear on reboot. |
| **tmpfs** | A temporary filesystem stored in volatile memory (RAM); data is lost on power-off. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to mount the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code. |
| **SMB / smbd** | Server Message Block protocol / its Linux daemon — enables file sharing over the network. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **USB quirk** | A kernel flag that overrides default USB device behavior to fix enumeration or compatibility issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount and where at boot. |
| **drift** | The difference between declared (desired) state and actual (detected) state of a system. |
| **systemd unit** | A service definition file managed by systemd, the init system on modern Linux. |
| **Docker Compose** | A tool for defining and running multi-container applications from a YAML manifest. |
| **noatime** | Mount option that skips updating file access timestamps, reducing write overhead. |
| **nofail** | Mount option that prevents boot failure if the device is unavailable. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:17 AM EST.*
