# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI/CD environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles, all confirmed as detected with **zero drift**:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

---

## Configuration & Components

### Playbook Inventory

All sandbox configuration is managed through Ansible playbooks in `~/homelab-iac`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format USB SSD, persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on port **8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured in `/etc/samba/smb.conf`, pointing to `/srv/ee-workspace`. Access is restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine`, mapping host port **8088** to container port **80**. The playbook includes a health-check loop that polls until HTTP 200 is returned.

### Working Inside the Read-Only Root

Because the root is immutable, enabling services requires `overlayroot-chroot` to write into the persistent base image:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in `enable_sandbox_services.yml` to persist service enablement across reboots.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | system | enabled via overlayroot-chroot |
| `smbd.service` | system | enabled via overlayroot-chroot |

### Playbook Execution Order

The correct provisioning sequence is:

1. **`fix_sandbox_usb_quirk.yml`** — Patch `cmdline.txt`, reboot to apply USB quirk.
2. **`setup_sandbox_ssd.yml`** — Format `/dev/sda1` as ext4, mount at `/mnt/ssd`, persist fstab via `overlayroot-chroot`.
3. **`sandbox-immutable.yml`** — Install `overlayroot`, write `/etc/overlayroot.conf`, rebuild initramfs.
4. **`enable_sandbox_services.yml`** — Enable Docker and Samba inside the persistent base image, start them, launch `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`.
5. **`deploy_ee_kanban_sandbox.yml`** — Configure Samba share and deploy the Kanban web systemd unit.
6. **`sandbox_nginx.yml`** — Install Docker, deploy Nginx container, verify HTTP 200 on port 8088.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative service entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled over USB (`nodiscard`) because many USB-to-SATA bridges don't support it reliably. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a particular USB device, often to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation that lets Linux share files with Windows, macOS, and other Linux machines. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Manages startup, dependencies, and restart policies for services. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the system matches its declared intent. |
| **IaC** | Infrastructure as Code — managing servers and services through machine-readable configuration files (here, Ansible playbooks) rather than manual setup. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:54 AM EST.*
