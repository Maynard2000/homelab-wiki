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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd + Python |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container runs with `restart_policy: unless-stopped` and is verified via an HTTP 200 health check on port 8088. The EE Kanban static web server uses `python3 -m http.server` on the same port (8088), serving from `/srv/ee-workspace/web`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

### Docker Compose

The `enable_sandbox_services.yml` playbook starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`, ensuring containerized workloads survive reboots via the persistent SSD.

---

## Deployment & Wiring

### Boot-Time Overlayroot Flow

1. `sandbox-immutable.yml` installs the `overlayroot` package and writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`.
2. `update-initramfs -u` rebuilds the initramfs so the overlay hook activates at boot.
3. On every boot, the SD card base is mounted read-only; a 1536 MB tmpfs overlay is layered on top.

### SSD Setup Sequence

1. `fix_sandbox_usb_quirk.yml` prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots (120 s timeout).
2. `setup_sandbox_ssd.yml` formats `/dev/sda1` as ext4 (`-L ee-ssd -E nodiscard`), mounts it at `/mnt/ssd`, and persists the fstab entry inside the overlayroot-chroot so it survives reboots.

### Service Enablement

Because the root is read-only, `enable_sandbox_services.yml` uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image. This ensures both services auto-start after every reboot without manual intervention.

### EE Kanban Deployment

`deploy_ee_kanban_sandbox.yml` performs two tasks:

- **Samba**: Appends a managed block to `/etc/samba/smb.conf` and restarts `smbd`.
- **Web**: Writes `/etc/systemd/system/ee-kanban-web.service` (user `maynard`, `Restart=always`, port 8088) and enables it via systemd.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles are detected, status is `active`, and no loaded models are present. The node is fully aligned with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that mounts a read-only base with a writable overlay, making the root filesystem immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, helping maintain performance. |
| **fstab** | `/etc/fstab` — the Linux file that declares which storage devices mount where at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux machines share files over the SMB/CIFS protocol, compatible with Windows. |
| **Nginx** | A high-performance web server and reverse proxy, often used to serve static content or proxy applications. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |
| **drift** | The difference between a node's declared (defined) state and its observed (detected) state. Zero drift means perfect alignment. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **USB quirk** | A kernel flag that forces a specific USB device to use a particular driver path, working around enumeration bugs. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:26 AM EST.*
