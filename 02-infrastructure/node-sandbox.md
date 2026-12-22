# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

### Immutable Root via Overlayroot

The root filesystem runs in **tmpfs overlay mode** (`tmpfs:size=1536m`). A read-only base image sits on the SD card, and a writable RAM-backed overlay is layered on top at boot. Any writes — package installs, config edits, file creation — vanish on reboot. To update the base OS, you disable the overlay (`-e overlay_mode=disabled`), reboot, patch, then re-enable it. The `overlayroot` package installs a hook into the initramfs so the overlay is active from the earliest boot stage.

### Persistent Storage: USB SSD

Because the root is ephemeral, persistent data lives on an externally attached USB [SSD](/glossary#ssd):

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

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed a discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs via `update-initramfs -u`. The config file is annotated with instructions for base-OS patching workflows.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying read-only root so changes survive reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots the node. This forces the kernel to use `usb-storage` driver mode (the `u` flag) for the ASMedia bridge, bypassing UAS which can cause enumeration failures on certain Pi USB controllers.

**Persistent Services** (`enable_sandbox_services.yml`): Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, ensuring these services start on every boot despite the ephemeral root. Also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**Nginx Container** (`sandbox_nginx.yml`): Deploys `nginx:alpine` via Docker with host port `8088` mapped to container port `80`. Includes a health-check loop that polls `http://<host>:8088` until HTTP 200 is returned.

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]`) at `/srv/ee-workspace` restricted to user `maynard`, and deploys a systemd unit (`ee-kanban-web.service`) running `python3 -m http.server 8088` from the workspace's `web/` directory.

---

## Deployment & Wiring

### Ports

| Service | Port | Protocol |
|---|---|---|
| Nginx (Docker) | `8088` | HTTP |
| EE Kanban web | `8088` | HTTP |
| Samba (smbd) | `445` | SMB |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; they are mutually exclusive deployments.

### Systemd Units

- **`ee-kanban-web.service`** — runs as user `maynard`, working directory `/srv/ee-workspace/web`, executes `python3 -m http.server 8088`, restart policy `always`, wanted by `multi-user.target`.

### Persistent Service Enablement

Because the root is immutable, standard `systemctl enable` writes are lost on reboot. The pattern used is:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable <service>'
```

This writes the symlink into the read-only base image's `/etc/systemd/system/multi-user.target.wants/`, making it permanent.

### Boot Sequence

1. Initramfs loads [overlayroot](/glossary#overlayroot) hook → mounts [tmpfs](/glossary#tmpfs) overlay on root
2. Kernel reads `cmdline.txt` → applies USB quirk for ASMedia device
3. systemd processes `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`
4. Enabled services ([Docker](/glossary#docker), smbd) start from base-image symlinks
5. Docker Compose stacks on `/mnt/ssd` launch via their own units or manual invocation

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents exist only until reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem |
| **TRIM** | A command that informs SSDs which blocks are no longer in use, enabling internal garbage collection |
| **UAS** | USB Attached SCSI — a protocol for faster USB storage; bypassed here via the `u` quirk flag |
| **fstab** | Filesystem table (`/etc/fstab`) — declares which devices mount where at boot |
| **Samba / smbd** | SMB/CIFS file-sharing service for Linux; `smbd` is the daemon process |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via YAML |
| **drift** | A state mismatch between defined intent (YAML) and detected

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:20 PM EST.*
