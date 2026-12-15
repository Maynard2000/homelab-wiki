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
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlayroot-chroot |

The Nginx container maps host port `8088` to container port `80` with an `unless-stopped` restart policy. The EE Kanban web service serves static HTML from `/srv/ee-workspace/web` on the same port `8088` — these two are mutually exclusive and should not run simultaneously.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** `maynard` only (guest access disabled)
- **Permissions:** `0664` file mask, `0775` directory mask

### Enabling Services on Immutable Root

Because the root filesystem is read-only, enabling systemd services requires writing through the overlay into the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This pattern is used in `enable_sandbox_services.yml` for both Docker and Samba, and in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the SSD mount.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start as enabled services.

### Key Playbook Workflows

**Immutable root setup** (`sandbox-immutable.yml`):
- Installs the `overlayroot` package via apt.
- Writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`.
- Runs `update-initramfs -u` to activate the hook.

**SSD provisioning** (`setup_sandbox_ssd.yml`):
- Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
- Mounts immediately at `/mnt/ssd`.
- Persists the fstab entry inside the base image via `overlayroot-chroot`.

**USB quirk fix** (`fix_sandbox_usb_quirk.yml`):
- Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`.
- Reboots the node (120-second timeout) to apply.

**Nginx deployment** (`sandbox_nginx.yml`):
- Installs `docker.io`, adds `maynard` to the `docker` group.
- Pulls `nginx:alpine` and runs it with port mapping `8088:80`.
- Verifies HTTP 200 response with retries (10 attempts, 2-second delay).

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`):
- Configures Samba share via `blockinfile` in `/etc/samba/smb.conf`.
- Creates `ee-kanban-web.service` systemd unit running `python3 -m http.server 8088` from `/srv/ee-workspace/web`.
- Both services restart on change via handlers.

### Drift Status

The node reports **zero drift** — all defined roles match detected state. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth extended filesystem, a standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces specific USB devices to use a particular driver or mode, fixing enumeration or compatibility issues. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | A free software implementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows and other systems. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **drift** | The difference between the operator's defined intent (what should be) and the detected state (what actually

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:13 PM EST.*
