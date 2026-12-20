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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd / Python HTTP |
| Samba (`smbd`) | — | Native service |
| Docker | — | Native service |

The Nginx container (`nginx_sandbox`) runs `nginx:alpine` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. The EE Kanban static web server (`ee-kanban-web.service`) also binds port 8088 via `python3 -m http.server`, serving from `/srv/ee-workspace/web`. These two services share the same port and are mutually exclusive — only one should be active at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Enabling Services on an Immutable Root

Because the root filesystem is read-only, standard `systemctl enable` calls won't persist. The `enable_sandbox_services.yml` playbook works around this by using `overlayroot-chroot` to write into the base image layer:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures Docker and Samba are enabled across reboots even though the live overlay is ephemeral.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start as enabled services.
5. **ee-kanban-web** or **nginx_sandbox** serves on port 8088.

### Key systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `network.target` |
| `docker.service` | System default | Enabled via overlayroot-chroot |
| `smbd.service` | System default | Enabled via overlayroot-chroot |

The `ee-kanban-web.service` runs as user `maynard`, executes `python3 -m http.server 8088` from the workspace directory, and is configured with `Restart=always` for resilience.

### Operational Notes

- **Updating the base OS:** Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`, reboot, apply patches, then re-enable the overlay.
- **SSD formatting:** The `setup_sandbox_ssd.yml` playbook formats `/dev/sda1` with `force: true` — this is destructive. It creates the mount point in the active overlay and persists the fstab entry via `overlayroot-chroot`.
- **Docker Compose:** The `enable_sandbox_services.yml` playbook runs `docker compose up -d` from `/mnt/ssd/ee-kanban`, keeping container definitions on persistent storage.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — everything is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem before handing off to systemd. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for hard drives and SSDs. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled over USB (`nodiscard`) because many USB bridges don't support it reliably. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol bugs. |
| **Samba / smbd** | A free reimplementation of Windows file-sharing protocols (SMB/CIFS) for Linux. `smbd` is the daemon that serves shared folders. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages boot sequence, services, and mounts. |
| **Ansible playbook** | A YAML file defining a sequence of automation tasks. Used here to declaratively configure nodes. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML manifest. |
| **drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its specification exactly. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:57 AM EST.*
