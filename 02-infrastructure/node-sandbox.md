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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (Python HTTP) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the active service depends on deployment order.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace` restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts an `ee-kanban` container via `docker compose up -d` from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### Persisting Changes on an Immutable Root

Because the root resets on reboot, critical configuration must be written into the **base image** using `overlayroot-chroot`. The `setup_sandbox_ssd.yml` and `enable_sandbox_services.yml` playbooks both use this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes directly to the read-only base layer so the change survives reboots.

### Key systemd Units

| Unit | Trigger | Action |
|---|---|---|
| `ee-kanban-web.service` | `deploy_ee_kanban_sandbox.yml` | Python HTTP on 8088 |
| `docker.service` | `enable_sandbox_services.yml` | Container runtime |
| `smbd.service` | `enable_sandbox_services.yml` | File sharing |

### Operational Workflow

To patch the base OS:

1. Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`.
2. Reboot — root is now writable.
3. Apply OS updates or config changes.
4. Re-run `sandbox-immutable.yml` with default `overlay_mode` to re-enable the overlay.
5. Reboot — root is immutable again.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile; contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use so it can internally clean them. `nodiscard` disables this, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a particular USB device, often to work around enumeration or protocol issues. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux machines share files over the SMB/CIFS protocol, compatible with Windows, macOS, and other Linux systems. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **overlayroot-chroot** | A command that enters the read-only base image's filesystem so you can make persistent changes that survive reboots. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:22 PM EST.*
