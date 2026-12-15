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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, share `ee-workspace` |
| Docker | — | Native, `docker.io` package |

> **Note:** Both Nginx and EE Kanban web target port `8088`. Only one can bind at a time; the active service depends on which was deployed last.

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (guest access disabled)
- **Permissions:** Create mask `0664`, directory mask `0775`
- **Force user:** `maynard`

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, systemd services must be enabled *inside* the persistent overlay using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the enablement symlinks into the base image so they survive reboots. The `enable_sandbox_services.yml` playbook also starts the EE Kanban Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads `overlayroot` hook → mounts tmpfs overlay on read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable Docker/Samba in base image, start services |
| 5 | `sandbox_nginx.yml` | Pull `nginx:alpine`, bind `:8088→:80` |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, create `ee-kanban-web.service` |

### Systemd Unit: `ee-kanban-web.service`

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and no services are defined at the profile level (they are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary File System — a filesystem that lives in RAM; contents are lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues. |
| **fstab** | File System Table — `/etc/fstab` lists filesystems to mount at boot. |
| **Samba / smbd** | An open-source implementation of SMB/CIFS networking, allowing Linux machines to share files with Windows and other systems. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **chroot** | Change Root — temporarily changing the apparent root directory for a process, used here to write into the base image beneath the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:36 PM EST.*
