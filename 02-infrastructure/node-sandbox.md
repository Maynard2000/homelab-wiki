# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](/glossary#ci-cd) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB SSD:

| Component | Detail |
|---|---|
| Device | ASMedia `174c:55aa` |
| Filesystem | ext4, label `ee-ssd` |
| Mount point | `/mnt/ssd` |
| Mount options | `defaults,noatime,nofail` |

A USB storage quirk (`usb-storage.quirks=174c:55aa:u`) is applied via `/boot/firmware/cmdline.txt` to ensure reliable device enumeration. The `nodiscard` flag on the ext4 format avoids TRIM commands over USB.

### Roles

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Services

**Samba (EE Workspace):** An authenticated share at `/srv/ee-workspace` is configured for user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. The share is browsable but not guest-accessible.

**EE Kanban Web Server:** A systemd unit (`ee-kanban-web.service`) runs `python3 -m http.server` on **port 8088**, serving static HTML from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Nginx (Docker):** A containerized `nginx:alpine` instance (`nginx_sandbox`) maps host port **8088** to container port 80. This overlaps with the Kanban web server — only one should be active at a time.

**Docker:** Installed via `docker.io`, user `maynard` is added to the `docker` group. Docker and Samba are enabled inside the persistent overlay using `overlayroot-chroot` to write into the base image's systemd configuration.

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent configuration changes (fstab entries, systemd enables) must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This chroots into the read-only base layer and modifies it directly, ensuring the change survives the next reboot.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088 | HTTP |
| Samba | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | upstream | enabled via overlayroot-chroot |
| `smbd.service` | upstream | enabled via overlayroot-chroot |

### Boot & Kernel Configuration

The file `/boot/firmware/cmdline.txt` carries the USB quirk parameter. The `fix_sandbox_usb_quirk.yml` playbook uses a regex replace to prepend `usb-storage.quirks=174c:55aa:u` if not already present, then triggers a reboot with a 120-second timeout.

### Deployment Order

1. **`fix_sandbox_usb_quirk.yml`** — ensures USB SSD is reliably detected at boot.
2. **`sandbox-immutable.yml`** — installs overlayroot, writes config, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — formats SSD, mounts at `/mnt/ssd`, persists fstab in base image.
4. **`enable_sandbox_services.yml`** — enables Docker and Samba in the persistent layer.
5. **`deploy_ee_kanban_sandbox.yml`** — configures Samba share and Kanban web service.
6. **`sandbox_nginx.yml`** — deploys Dockerized Nginx (alternative to Kanban web).

### Drift Remediation

Since the node reports `detected: unreachable`, the next step is to confirm network connectivity and SSH access, then re-run discovery to populate the `detected` roles and services fields. If the node has been rebuilt, replay the full playbook sequence above in order.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for HDDs and SSDs. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB bridges often don't support it reliably. |
| **USB quirk** | A kernel parameter that forces a specific driver behavior for a USB device, working around enumeration or protocol issues. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation allowing file sharing with Windows, macOS, and Linux clients. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **fstab** | `/etc/fstab` — the file that defines how disk partitions are mounted at boot. |
| **drift** | A discrepancy between the *defined* (desired) state and the *detected* (actual) state of a node. |
| **chroot** | Change root — temporarily alter the apparent root directory for a process, used here to modify the base image beneath the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:10 AM EST.*
