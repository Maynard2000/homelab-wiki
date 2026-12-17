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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd, auth: `maynard` |
| Docker | — | systemd |

> **Note:** Nginx and EE Kanban web both bind port 8088. Only one can be active at a time unless port mappings are adjusted.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`, ensuring containerized workloads survive reboots via the persistent SSD.

---

## Deployment & Wiring

### Bootstrapping Order

The playbooks must be applied in sequence:

1. **`fix_sandbox_usb_quirk.yml`** — patches `cmdline.txt`, reboots (120 s timeout)
2. **`sandbox-immutable.yml`** — installs `overlayroot`, writes `/etc/overlayroot.conf`, rebuilds initramfs
3. **`setup_sandbox_ssd.yml`** — formats `/dev/sda1`, mounts to `/mnt/ssd`, persists fstab entry via `overlayroot-chroot`
4. **`enable_sandbox_services.yml`** — enables Docker & Samba inside the overlay using `overlayroot-chroot`, starts `ee-kanban` Compose stack
5. **`sandbox_nginx.yml`** or **`deploy_ee_kanban_sandbox.yml`** — deploy web services

### Key systemd Units

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, user `maynard`, `Restart=always`
- **`docker.service`** / **`smbd.service`** — enabled via `overlayroot-chroot` so they persist across reboots

### overlayroot-chroot Pattern

Because the root is read-only, persistent configuration changes (fstab entries, systemd enables) must be written into the base image using `overlayroot-chroot /bin/bash -c '...'`. This is the standard pattern for any permanent change on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the Linux file that defines which storage devices mount where at boot. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS (the Windows file-sharing protocol). |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |
| **drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:14 PM EST.*
