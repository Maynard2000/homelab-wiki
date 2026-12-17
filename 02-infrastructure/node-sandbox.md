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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to cmdline.txt |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Service: EE Kanban Web

A static web server for the EE Kanban board runs as a systemd unit (`ee-kanban-web.service`):

- **User:** `maynard`
- **Working directory:** `/srv/ee-workspace/web`
- **ExecStart:** `python3 -m http.server 8088`
- **Restart policy:** `always`
- **Wanted by:** `multi-user.target`

### Samba Share

An authenticated Samba share (`[ee-workspace]`) exposes `/srv/ee-workspace` to user `maynard` only (guest access disabled). File masks are set to `0664` / `0775` for group-writable collaboration.

### Nginx Container

A Docker-based Nginx (`nginx:alpine`) runs as container `nginx_sandbox`, mapping host port **8088** to container port **80**. It uses `restart_policy: unless-stopped` and is verified via an HTTP 200 health check post-deploy.

### Docker & Samba Persistence

Because the root is read-only, enabling services requires writing inside the overlay's base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook runs `systemctl enable docker.service smbd.service` inside the chroot, then starts them in the live session.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (container) | 8088 | HTTP |
| EE Kanban web | 8088 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both Nginx and EE Kanban web target port 8088 — only one should be active at a time.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `simple` | `multi-user.target` |
| `docker.service` | system | enabled via chroot |
| `smbd.service` | system | enabled via chroot |

### Deployment Order

1. **`fix_sandbox_usb_quirk.yml`** — patches kernel cmdline, reboots (120 s timeout).
2. **`sandbox-immutable.yml`** — installs overlayroot, writes config, rebuilds initramfs.
3. **`setup_sandbox_ssd.yml`** — formats SSD, mounts to `/mnt/ssd`, persists fstab in base image.
4. **`enable_sandbox_services.yml`** — enables Docker & Samba inside the overlay base.
5. **`sandbox_nginx.yml`** or **`deploy_ee_kanban_sandbox.yml`** — deploys the web workload.

### Drift Status

The node reports **zero drift**: all three defined roles are detected, status is `active`, and no loaded models are present. The node is fully aligned with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device that doesn't enumerate correctly by default. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS protocols, allowing Linux machines to share files with Windows and other systems. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — network file-sharing protocols originally from Windows. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices and mount points the OS should mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and deploy systems over SSH. |
| **Drift** | The difference between a node's declared (defined) state and its observed (detected) state. |
| **Chroot** | Change root — temporarily changing the apparent root directory for a process, used here to write to the base image beneath the overlay. |
| **Docker** | A platform for building and running containers — lightweight, isolated processes sharing the host kernel. |
| **Nginx** | A high-performance web server and reverse proxy, commonly used to serve static content or proxy applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:04 AM EST.*
