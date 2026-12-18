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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | `8088` | Docker container |
| EE Kanban web | `8088` | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port `8088`. Only one can be active at a time; they serve different purposes and should not run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`.

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with restart policy `unless-stopped`, mapping host port `8088` to container port `80`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted inside the overlay via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service` as enabled units.

### Key Deployment Patterns

**Persisting inside the overlay:** Because the root resets on reboot, critical configuration (fstab entries, systemd enables) must be written into the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

**Initramfs rebuild:** The `sandbox-immutable.yml` playbook runs `update-initramfs -u` only when the overlay config actually changes, avoiding unnecessary rebuilds.

**USB quirk application:** The `fix_sandbox_usb_quirk.yml` playbook uses a regex replace on `/boot/firmware/cmdline.txt` to prepend the quirk string (idempotent — skips if already present), then triggers a reboot with a 120-second timeout.

**Nginx verification:** The `sandbox_nginx.yml` playbook includes a post-deploy health check — it polls `http://{{ ansible_host }}:8088` from localhost, retrying up to 10 times with a 2-second delay, expecting HTTP 200.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift**: all three defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks rather than declarative service entries).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is lost on reboot. Used here as the writable layer over a read-only root. |
| **overlayroot** | A Debian package that layers a writable overlay (tmpfs or disk) on top of a read-only root filesystem. Changes vanish on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory by the kernel at boot, before the real root is mounted. Hooks here run before the overlay is set up. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid State Drive — flash-based storage with no moving parts. |
| **USB quirk** | A kernel flag that forces specific behavior for a USB device (here, `u` = use usb-storage driver instead of UAS) to work around enumeration or reliability issues. |
| **fstab** | `/etc/fstab` — the system file that tells Linux which filesystems to mount at boot, where, and with what options. |
| **systemd** | The init system and service manager for modern Linux. Manages startup, service lifecycle, and dependencies. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS (the Windows file-sharing protocol). `smbd` is the daemon that serves shares. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **ext4** | The standard Linux journaling filesystem. `nodiscard` disables TRIM/discard, which is appropriate for USB-attached storage. |
| **Drift** | The difference between *defined* intent (what you declared) and *detected* reality (what the machine actually has). Zero drift = perfect alignment. |
| **Ansible playbook** | A YAML file describing a set of tasks to automate on remote hosts. The homelab uses playbooks as the single source of truth for configuration. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:21 PM EST.*
