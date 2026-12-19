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
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` with `force user = maynard` and directory mask `0775`.

### Service Persistence on Immutable Root

Because the root filesystem resets on reboot, enabling systemd services requires writing into the **base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures the service symlinks survive the next reboot by modifying the read-only base layer rather than the ephemeral overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** starts enabled services (Docker, smbd) from the base image.
4. **fstab** mounts `LABEL=ee-ssd` at `/mnt/ssd` with `nofail` (boot continues if SSD absent).

### Key Playbook Workflows

**Immutable root setup** (`sandbox-immutable.yml`):
- Installs `overlayroot` package
- Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`
- Runs `update-initramfs -u` to activate the hook

**SSD provisioning** (`setup_sandbox_ssd.yml`):
- Formats `/dev/sda1` as ext4 with `-L ee-ssd -E nodiscard`
- Mounts immediately and persists fstab entry via `overlayroot-chroot`

**USB quirk fix** (`fix_sandbox_usb_quirk.yml`):
- Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`
- Reboots with 120s timeout to apply

**Nginx deployment** (`sandbox_nginx.yml`):
- Installs `docker.io`, adds `maynard` to docker group
- Runs `nginx:alpine` container mapping host `8088` → container `80`
- Verifies HTTP 200 response with 10 retries

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`):
- Configures authenticated Samba share at `/srv/ee-workspace`
- Creates `ee-kanban-web.service` running `python3 -m http.server 8088`
- Both services restart via handlers on config change

### Drift Status

The node reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node YAML (`services.defined: []`), meaning Docker containers and systemd units are managed outside the profile inventory, directly through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents vanish on reboot |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use, enabling internal garbage collection |
| **USB quirk** | A kernel flag that overrides default USB device behavior for problematic hardware |
| **fstab** | `/etc/fstab` — file listing filesystems to mount at boot |
| **nofail** | Mount option allowing boot to continue if the device is missing |
| **noatime** | Mount option disabling access-time updates for performance |
| **systemd** | Linux init system and service manager |
| **Samba / smbd** | SMB/CIFS file-sharing protocol implementation for Linux |
| **Docker** | Container platform for running isolated applications in containers |
| **Ansible** | Agentless automation tool using YAML playbooks for configuration management |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definitions |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:27 PM EST.*
