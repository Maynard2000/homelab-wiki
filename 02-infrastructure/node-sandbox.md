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
| Nginx (`nginx:alpine`) | 8088 → 80 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban bind host port **8088**. Only one can be active at a time; they serve different purposes (reverse-proxy vs. static Kanban HTML).

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`:

- **Share name:** `ee-workspace`
- **Access:** user `maynard` only (no guest)
- **Permissions:** `create mask 0664`, `directory mask 0775`
- **Force user:** `maynard`

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and brings up a `docker compose` stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with restart policy `unless-stopped` and verifies HTTP 200 on port 8088.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → tmpfs overlay mounts over SD-card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted inside the overlay base) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Deployment Details

- **overlayroot-chroot:** Because the root is read-only, persistent changes (fstab entries, `systemctl enable`) must be written into the base image via `overlayroot-chroot /bin/bash -c '...'`. This is used in both `setup_sandbox_ssd.yml` and `enable_sandbox_services.yml`.
- **Initramfs rebuild:** `sandbox-immutable.yml` runs `update-initramfs -u` only when the overlay config changes, ensuring the hook is baked in.
- **USB quirk reboot:** `fix_sandbox_usb_quirk.yml` uses a regex-replace to prepend the quirk string to `cmdline.txt`, then triggers a reboot with a 120-second timeout.
- **Nginx verification:** `sandbox_nginx.yml` polls `http://{{ ansible_host }}:8088` from localhost with up to 10 retries (2-second delay) before reporting success.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports:

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |
| Loaded models | none |

No services are formally registered in the node YAML's `services` block — they are managed entirely through playbooks and Docker Compose.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, so changes reset on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem before the kernel hands off. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Often unreliable over USB, hence `nodiscard`. |
| **fstab** | `/etc/fstab` — the system file that tells Linux which filesystems to mount at boot and where. |
| **Samba / smbd** | A service that lets Linux share files over the SMB/CIFS protocol, commonly used for Windows file sharing. |
| **Nginx** | A lightweight web server and reverse proxy, often run in containers for serving static content or proxying requests. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **systemd** | The default init system and service manager on modern Linux — handles boot, service lifecycle, and dependencies. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means they match. |
| **Ansible playbook** | A YAML file containing a list of tasks that Ansible executes on target hosts to configure or deploy software. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a particular USB device, often to work around enumeration or protocol issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:19 AM EST.*
