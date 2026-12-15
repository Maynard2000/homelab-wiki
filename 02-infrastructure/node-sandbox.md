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
| `fix_sandbox_usb_quirk.yml` | Apply kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The overlay mode is parameterised via the `overlay_mode` variable, allowing toggling to `disabled` for maintenance windows.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot`. This two-step approach (mount now + persist in base) ensures the SSD is available both in the current session and after reboot.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services in the live session. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 → 80 | Docker container |
| EE Kanban Web | 8088 | systemd (`ee-kanban-web.service`) |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container (`nginx:alpine`) runs with `restart_policy: unless-stopped` and maps host port 8088 to container port 80. The EE Kanban web service uses Python's built-in `http.server` on port 8088, serving static HTML from `/srv/ee-workspace/web`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share `[ee-workspace]` pointing to `/srv/ee-workspace`. Access is restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `/boot/firmware/cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service` (all enabled in the base image).

### Applying Changes

Because the root is ephemeral, any configuration change must be persisted into the base image via `overlayroot-chroot`. The standard workflow:

1. Disable overlay: `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled`
2. Reboot and apply changes (install packages, enable services, edit configs).
3. Re-enable overlay: `ansible-playbook sandbox-immutable.yml` (default `overlay_mode=tmpfs:size=1536m`).
4. Reboot — changes are now baked into the read-only base.

### Drift Status

The node reports **zero drift** — all three defined roles are detected as active, and the node status is `active` across defined, detected, and future states. No loaded models are associated with this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **tmpfs** | Temporary file system — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because USB bridges often don't support it reliably. |
| **fstab** | Filesystem table (`/etc/fstab`) — lists devices and mount points the system should mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services (SMB/CIFS protocol) compatible with Windows, macOS, and Linux. `smbd` is the daemon. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Ansible playbook** | A YAML file defining ordered tasks to automate configuration management across hosts. |
| **overlayroot-chroot** | A command that enters a chroot environment of the underlying read-only base image, allowing persistent edits despite the overlay. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment. |
| **USB quirk** | A kernel parameter that forces specific USB

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:57 PM EST.*
