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
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Docker-based Nginx reverse proxy |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| `ee-kanban-web` | 8088 | systemd (python3 http.server) |
| `nginx_sandbox` | 8088→80 | Docker container |
| `smbd` | 445 | systemd (Samba) |
| `docker` | — | systemd |

The **EE Kanban** workspace lives at `/srv/ee-workspace` on the SSD, served via both an authenticated Samba share (user `maynard`, masks `0664`/`0775`) and a static HTTP server on port **8088**. The Nginx container (`nginx:alpine`) also binds host port 8088, so only one of these two web services can be active at a time.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes must be written into the **base image** using `overlayroot-chroot`. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes into the underlying read-only layer so the change survives reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** (`docker`, `smbd`, `ee-kanban-web`) start from the base image.

### Key Deployment Commands

| Task | Command |
|---|---|
| Full immutable setup | `ansible-playbook sandbox-immutable.yml` |
| Patch base OS | `-e overlay_mode=disabled`, reboot, patch, re-enable |
| SSD format & mount | `ansible-playbook setup_sandbox_ssd.yml` |
| USB quirk fix | `ansible-playbook fix_sandbox_usb_quirk.yml` |
| Enable services | `ansible-playbook enable_sandbox_services.yml` |
| Deploy Kanban | `ansible-playbook deploy_ee_kanban_sandbox.yml` |
| Deploy Nginx | `ansible-playbook sandbox_nginx.yml` |

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node profile (`services.defined: []`), meaning service state is managed entirely through playbooks rather than the central inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard, journaled Linux filesystem. |
| **TRIM / nodiscard** | TRIM tells SSDs which blocks are no longer in use. `nodiscard` disables this, useful over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a USB device, often to fix enumeration or compatibility issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | A service that provides file sharing over SMB/CIFS protocol, allowing Linux to share files with Windows, macOS, and other Linux machines. |
| **Nginx** | A high-performance web server and reverse proxy, commonly used to serve static content or forward requests. |
| **Docker** | A platform for running applications in isolated containers, each with its own filesystem and dependencies. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage servers declaratively. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means perfect alignment. |
| **`overlayroot-chroot`** | A command that lets you make changes to the underlying read-only base image while the overlay is active, ensuring persistence across reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:28 PM EST.*
