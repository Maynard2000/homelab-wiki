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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD mount |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes must be written into the **base image** using `overlayroot-chroot`. This command enters the underlying read-only filesystem so edits survive across reboots. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

The same technique is used in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the SSD mount.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlay |

> **Note:** Both Nginx and EE Kanban web bind to port **8088**. Only one can be active at a time; they serve different purposes (reverse proxy vs. static Kanban HTML).

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### EE Kanban Web Service

A dedicated systemd unit (`ee-kanban-web.service`) runs a Python HTTP server on port 8088, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always` for resilience.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Commands

| Action | Command |
|---|---|
| Apply immutable root | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled` |
| Format & mount SSD | `ansible-playbook setup_sandbox_ssd.yml` |
| Fix USB enumeration | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services persistently | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Nginx container | `ansible-playbook sandbox_nginx.yml` |
| Deploy Kanban + Samba | `ansible-playbook deploy_ee_kanban_sandbox.yml` |

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node profile (`services.defined: []`), meaning container and systemd services are managed outside the central inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — everything is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem before handing off to systemd. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for hard drives and SSDs. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally clean them. Disabled over USB (`nodiscard`) because many USB bridges don't support it reliably. |
| **fstab** | `/etc/fstab` — the file that tells Linux which disks/partitions to mount at boot and where. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages startup, services, and logging. |
| **Samba (smbd)** | Software that lets Linux share files over SMB/CIFS protocol, the standard used by Windows and macOS for network file sharing. |
| **Nginx** | A high-performance web server and reverse proxy, commonly used to serve static sites or forward requests to backend applications. |
| **Docker** | A platform for running applications in isolated containers — lightweight, portable packages that include everything the app needs. |
| **drift** | The difference between what you *defined* (intent) and what the machine is *actually running* (reality). Zero drift means perfect alignment. |
| **IaC** | Infrastructure as Code — managing servers and networks through declarative code (like Ansible playbooks) instead of manual configuration. |
| **Ansible playbook** | A YAML file containing a list of tasks that Ansible executes on target machines to configure or deploy software. |
| **overlayroot-chroot** | A command that lets you enter the underlying read-only base filesystem beneath the overlay, so changes persist across reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:35 AM EST.*
