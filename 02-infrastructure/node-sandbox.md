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
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port **8088** — they cannot run simultaneously. The Nginx container (`nginx_sandbox`) uses `nginx:alpine` with an `unless-stopped` restart policy. The Kanban web service runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (guest access disabled)
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Docker on an Immutable Root

Because the root filesystem is read-only, Docker and Samba must be enabled inside the persistent base image using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook handles this:

```
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the underlying base image so services survive reboots. The playbook then starts both services immediately in the active overlay.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and any enabled containers.

### Playbook Execution Order

When provisioning a fresh sandbox, run playbooks in this order:

1. `fix_sandbox_usb_quirk.yml` — patches `cmdline.txt`, reboots
2. `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs, reboots
3. `setup_sandbox_ssd.yml` — formats SSD, mounts at `/mnt/ssd`, persists fstab
4. `enable_sandbox_services.yml` — enables Docker & Samba in base image
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy workload

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web` | `/etc/systemd/system/ee-kanban-web.service` | `deploy_ee_kanban_sandbox.yml` |
| `docker` | system default | `enable_sandbox_services.yml` |
| `smbd` | system default | `enable_sandbox_services.yml` |

The `ee-kanban-web` unit runs as user `maynard`, uses `Restart=always`, and is `WantedBy=multi-user.target`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — everything is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is mounted. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **systemd** | The init system and service manager on modern Linux. Manages startup, dependencies, and restart policies for daemons. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS (the Windows file-sharing protocol). `smbd` is the daemon that handles file shares. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight Docker containers. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks. Playbooks are idempotent — running them repeatedly produces the same result. |
| **Drift** | The difference between the *defined* (desired) state and the *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol bugs. |
| **`overlayroot-chroot`** | A command that lets you run shell commands inside the *underlying* read-only base image, bypassing the active overlay. Used to persist changes that must survive re

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:55 AM EST.*
