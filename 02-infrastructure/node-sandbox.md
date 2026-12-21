# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Dockerized Nginx reverse proxy |

### Services & Ports

| Service | Port | Unit / Container |
|---|---|---|
| Nginx (Docker) | `8088` | `nginx_sandbox` container |
| EE Kanban Web | `8088` | `ee-kanban-web.service` |
| Samba (`smbd`) | 445 | `smbd.service` |
| Docker | — | `docker.service` |

> **Note:** Both Nginx and EE Kanban bind host port `8088`. Only one can be active at a time; the other must be stopped or remapped.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664` / `0775`). Guest access is explicitly denied.

### Docker Workloads

The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the persistent base image, then starts them in the live overlay. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`, mapping host `8088` to container port `80`, and verifies HTTP 200 from localhost.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted inside the base image via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service` as enabled units.

### Applying Changes to the Base Image

Because the root is ephemeral, any permanent change requires a two-phase process:

```bash
# Phase 1: Disable overlay, reboot, make changes
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# ... reboot, install packages, edit configs ...

# Phase 2: Re-enable overlay
ansible-playbook sandbox-immutable.yml
# ... reboot ...
```

The `overlayroot-chroot` command provides a shortcut for single-file edits (e.g., fstab entries, systemd enables) without a full disable/reboot cycle.

### Key systemd Units

- **`ee-kanban-web.service`** — runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` as user `maynard`, with `Restart=always`.
- **`smbd.service`** — standard Samba daemon, enabled via `overlayroot-chroot`.
- **`docker.service`** — standard Docker daemon, enabled via `overlayroot-chroot`.

### Drift & Remediation

With `drift: present` and `detected: unreachable`, the node needs to be brought online and a discovery pass run to reconcile defined roles against actual state. Once reachable, re-running the full playbook suite will re-establish the immutable base, SSD mount, and service stack.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **USB quirk** | A kernel flag that forces specific USB device behavior (here, `u` = ignore UAS, use standard USB mass-storage driver) to work around enumeration bugs. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM tells an SSD which blocks are no longer in use; `nodiscard` disables this for USB-attached drives that don't support it reliably. |
| **Samba / smbd** | Software providing file-sharing (SMB/CIFS protocol) so other machines can access directories over the network. |
| **systemd** | The init system and service manager on modern Linux; manages startup, dependencies, and restart policies. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **Drift** | The difference between the operator-defined desired state and the machine-detected actual state; drift means they disagree. |
| **`overlayroot-chroot`** | A helper command that runs commands inside the persistent base image (not the live overlay), used to make permanent changes without disabling the overlay. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:05 PM EST.*
