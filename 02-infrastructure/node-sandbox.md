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

**EE Kanban Web Server** — A systemd unit (`ee-kanban-web.service`) runs a Python 3 HTTP server on **port 8088**, serving static files from `/srv/ee-workspace/web`. It runs as user `maynard` with `Restart=always`.

**Samba Share** — An authenticated share `[ee-workspace]` is configured in `/etc/samba/smb.conf`, pointing to `/srv/ee-workspace`. Access is restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

**Nginx Container** — A Docker container (`nginx_sandbox`) runs `nginx:alpine`, mapping host port **8088** to container port **80**. It uses `restart_policy: unless-stopped` and the playbook includes a health-check loop verifying HTTP 200 before reporting success.

### Working Inside the Read-Only Root

Because the root filesystem is immutable, enabling services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This chroots into the persistent base layer so systemd enable-symlinks survive reboots. The same technique is used in `setup_sandbox_ssd.yml` to persist the `/mnt/ssd` fstab entry.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| EE Kanban Web | 8088 | HTTP |
| Nginx (Docker) | 8088→80 | HTTP |
| Samba (smbd) | 445 | SMB |

> **Note:** Both the Kanban web server and Nginx container bind to port 8088. Only one can be active at a time; they serve different purposes (static Kanban HTML vs. general-purpose reverse proxy).

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `python3 -m http.server` | `network.target` |
| `docker.service` | Docker daemon | Enabled via overlayroot-chroot |
| `smbd.service` | Samba daemon | Enabled via overlayroot-chroot |

### Ansible Execution Order

The recommended deployment sequence for a fresh sandbox:

1. **`fix_sandbox_usb_quirk.yml`** — Patch `cmdline.txt`, reboot to apply USB quirk.
2. **`setup_sandbox_ssd.yml`** — Format SSD, mount at `/mnt/ssd`, persist fstab in base image.
3. **`sandbox-immutable.yml`** — Install overlayroot, configure tmpfs mode, rebuild initramfs.
4. **`enable_sandbox_services.yml`** — Enable Docker and Samba in the persistent base layer.
5. **`deploy_ee_kanban_sandbox.yml`** — Configure Samba share and Kanban web service.
6. **`sandbox_nginx.yml`** — Deploy Nginx container (if reverse-proxy role is needed).

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected roles, and status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service-level monitoring is handled at the playbook level rather than the profile inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **SMB** | Server Message Block — the network file-sharing protocol used by Samba to expose directories to other machines. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts; here, a USB-attached drive for persistent data. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled over USB (`nodiscard`) because many USB bridges don't support it reliably. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (here, tmpfs) on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. Overlayroot hooks in here. |
| **fstab** | `/etc/fstab` — the system file that declares which storage devices mount where at boot. |
| **chroot** | Change root — temporarily change the apparent root directory for a process. `overlayroot-chroot` targets the persistent base image rather than the live overlay. |
| **systemd** | The init system and service manager on modern Linux; it starts, stops, and monitors daemons via unit files. |
| **Drift** | The difference between *defined* intent (what you declared) and *detected* reality (what the machine actually has). Zero drift means perfect alignment. |
| **Quirk (USB)** | A kernel-level workaround for hardware that doesn't fully comply with USB standards. Here, it forces the ASMedia bridge into a compatible mode. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:18 AM EST.*
