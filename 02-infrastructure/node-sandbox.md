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
| `setup_sandbox_ssd.yml` | Format USB SSD, mount & persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service Configurations

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on port **8088**, serving static HTML from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured in `/etc/samba/smb.conf`, pointing to `/srv/ee-workspace`. Access is restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine`, mapping host port **8088** to container port **80**. The playbook includes a health-check loop that polls until HTTP 200 is returned.

### Overlayroot-Chroot Pattern

Because the root filesystem is read-only, services that need persistent state (Docker, Samba) must be enabled inside the overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the enablement symlinks into the base image layer so they survive across overlay resets. The same pattern is used to persist the SSD fstab entry.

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

1. **`fix_sandbox_usb_quirk.yml`** — Patches `cmdline.txt`, reboots (120 s timeout).
2. **`sandbox-immutable.yml`** — Installs `overlayroot`, writes `/etc/overlayroot.conf`, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 (`ee-ssd`, `nodiscard`), mounts at `/mnt/ssd`, persists fstab via `overlayroot-chroot`.
4. **`enable_sandbox_services.yml`** — Enables Docker and Samba inside the overlay, starts them, launches `ee-kanban` via `docker compose up -d` from `/mnt/ssd/ee-kanban`.
5. **`sandbox_nginx.yml`** — Ensures Docker is present, adds `maynard` to the `docker` group, runs the Nginx container, verifies HTTP 200 on port 8088.
6. **`deploy_ee_kanban_sandbox.yml`** — Configures Samba share, deploys `ee-kanban-web.service`, restarts both services.

### Drift Status

The node's `profile_infra.yaml` reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally defined in the profile (services are managed at the playbook level rather than declared in the node YAML).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (contents lost on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them; often disabled over USB. |
| **fstab** | `/etc/fstab` — the Linux file that declares which storage devices mount where at boot. |
| **SMB / Samba** | Server Message Block protocol; Samba is the Linux implementation that lets Linux share files with Windows and other SMB clients. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Docker** | A platform for running applications in isolated containers. |
| **Nginx** | A high-performance web server and reverse proxy. |
| **Drift** | The difference between declared (defined) configuration and what is actually running (detected) on a node. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **overlayroot-chroot** | A command that enters the base (read-only) filesystem layer so you can make persistent changes that survive overlay resets. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:49 AM EST.*
