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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to `cmdline.txt` |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent system-level changes (systemd enables, fstab entries) must be written into the **base image** using `overlayroot-chroot`. This command enters the underlying read-only rootfs from within the running overlay, allowing edits that survive the next reboot:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

The same technique is used in `setup_sandbox_ssd.yml` to append the SSD mount entry to `/etc/fstab` inside the base image.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port **8088** — they cannot run simultaneously. The Nginx deployment (`sandbox_nginx.yml`) runs `nginx:alpine` in Docker with `restart_policy: unless-stopped`. The Kanban web service (`deploy_ee_kanban_sandbox.yml`) uses a Python `http.server` on port 8088 serving from `/srv/ee-workspace/web`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only, no guest access
- **Permissions:** `create mask 0664`, `directory mask 0775`

### Docker Compose Workloads

The `enable_sandbox_services.yml` playbook starts Docker Compose stacks from `/mnt/ssd/ee-kanban`, leveraging the persistent SSD for container images and compose files that would otherwise be lost on reboot.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** reads `/boot/firmware/cmdline.txt` → applies `usb-storage.quirks=174c:55aa:u`.
3. **systemd** reads `/etc/fstab` (from base image) → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, `ee-kanban-web`.

### Key Systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `deploy_ee_kanban_sandbox.yml` |
| `docker.service` | system default | `enable_sandbox_services.yml` |
| `smbd.service` | system default | `enable_sandbox_services.yml` |

The `ee-kanban-web.service` runs as user `maynard`, executes `python3 -m http.server 8088` from `/srv/ee-workspace/web`, and is configured with `Restart=always`.

### Operational Workflow

To make persistent changes to the sandbox:

1. Disable overlay: `ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled`
2. Reboot the node.
3. Apply changes (install packages, enable services, edit configs).
4. Re-enable overlay: `ansible-playbook sandbox-immutable.yml`
5. Reboot again — changes are now baked into the base image.

For day-to-day ephemeral work, simply SSH in and operate normally; everything resets on reboot.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay (tmpfs) on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid State Drive — non-volatile flash storage. |
| **USB quirk** | A kernel parameter that forces specific behavior for a USB device (here, the `u` flag forces USB-storage mode for the ASMedia bridge). |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. Disabled here (`nodiscard`) because TRIM over USB is unreliable. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The init system and service manager used by modern Linux distributions. |
| **Samba / smbd** | Software that implements SMB/CIFS networking, allowing Linux to share files with Windows and other systems. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:45 PM EST.*
