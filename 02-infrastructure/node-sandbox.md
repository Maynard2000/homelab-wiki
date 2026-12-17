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
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Both Nginx and EE Kanban web bind to port **8088**. Only one can be active at a time; they serve different purposes (reverse proxy vs. static Kanban HTML).

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only, no guest access
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped` and verifies HTTP 200 on port 8088.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (persisted inside the overlay base image using `overlayroot-chroot`).
4. **Services** start: Docker, smbd, and any enabled units.

### Key Deployment Patterns

**Persisting changes to the immutable base:** Because the root is read-only, standard Ansible `copy` or `lineinfile` tasks write only to the ephemeral overlay. The playbooks use `overlayroot-chroot` to write into the actual base image:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This pattern appears in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` (for fstab persistence).

**USB quirk fix:** `fix_sandbox_usb_quirk.yml` uses a regex-replace on `/boot/firmware/cmdline.txt` to prepend the quirk string (idempotent — skips if already present), then triggers a reboot with a 120-second timeout.

**Nginx verification:** `sandbox_nginx.yml` delegates an HTTP check back to the control node (`delegate_to: localhost`), polling up to 10 times with 2-second delays until it receives a 200 response.

### Drift Status

Per the infrastructure profile, the sandbox node reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning container and systemd services are managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot. Used here as the writable layer of the overlay. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem. Changes vanish on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = use usb-storage driver instead of UAS) to avoid enumeration failures. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **Samba / smbd** | Samba is a software suite providing file sharing between Linux and Windows systems. `smbd` is the daemon that handles file-sharing requests. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between declared intent (what you say should be true) and detected reality (what's actually running). Zero drift = perfect alignment. |
| **overlayroot-chroot** | A command that lets you run commands inside the *base* (persistent) filesystem rather than the ephemeral overlay — essential for making permanent changes on an immutable system. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:58 AM EST.*
