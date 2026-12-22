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

The sandbox is managed by a suite of Ansible playbooks in `~/homelab-iac/playbooks/`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Dockerized Nginx on port 8088 |

### Key Services & Ports

| Service | Port | Unit / Method |
|---|---|---|
| EE Kanban Web | `8088` | `ee-kanban-web.service` |
| Nginx (Docker) | `8088` | `nginx_sandbox` container |
| Samba (`smbd`) | 445 | `smbd.service` |
| Docker | — | `docker.service` |

> **Note:** Both the Kanban web server and Nginx container bind to port `8088`. Only one can be active at a time; the `sandbox_nginx.yml` playbook deploys Nginx as a Docker container, while `deploy_ee_kanban_sandbox.yml` runs a Python `http.server` via systemd.

### Samba Share

The `ee-workspace` share is configured in `/etc/samba/smb.conf` via Ansible `blockinfile`:

- **Path:** `/srv/ee-workspace`
- **Access:** authenticated only, user `maynard`
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Docker & Container Workloads

Docker is enabled inside the overlayroot base image using `overlayroot-chroot` to run `systemctl enable` commands that persist across reboots. The `enable_sandbox_services.yml` playbook also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot-Time Configuration

The `sandbox-immutable.yml` playbook performs these steps in order:

1. **Install** the `overlayroot` package via `apt`.
2. **Write** `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"` and `overlayroot_cfgdisk="disabled"`.
3. **Rebuild initramfs** (`update-initramfs -u`) so the overlay hook activates at boot.

The `fix_sandbox_usb_quirk.yml` playbook prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and triggers a reboot with a 120-second timeout.

### SSD Setup Sequence

The `setup_sandbox_ssd.yml` playbook:

1. Formats `/dev/sda1` as ext4 with label `ee-ssd` and `-E nodiscard`.
2. Creates `/mnt/ssd` in the active overlay.
3. Mounts immediately via `ansible.posix.mount`.
4. **Persists** the fstab entry inside the read-only base image using `overlayroot-chroot`, appending `LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2` to `/etc/fstab`.

### Systemd Units

The `ee-kanban-web.service` unit runs a Python HTTP server on port `8088` from `/srv/ee-workspace/web` under user `maynard` with `Restart=always`. It is enabled and started via the playbook's handler with `daemon_reload: true`.

### Service Persistence Pattern

Because the root filesystem is immutable, enabling services requires a two-step approach:

1. **Persist** the enable state inside the base image: `overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'`
2. **Start** the service in the current session: `ansible.builtin.service` with `state: started, enabled: true`

This pattern ensures services survive reboots despite the ephemeral root.

### Drift & Remediation

The current `drift: present` status means the defined state (active, with roles) does not match the detected state (unreachable, no roles). Remediation involves bringing the node online and running the full playbook suite to reconcile configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem; contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to mount the real root. |
| **ext4** | Fourth Extended Filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | Filesystem Table (`/etc/fstab`) — lists devices and mount points to be mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file and print sharing over SMB/CIFS protocol, compatible with Windows. |
| **Docker** | A platform for running applications in isolated containers. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure systems over SSH. |
| **Drift** | A mismatch between the defined (desired) state and the

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:34 PM EST.*
