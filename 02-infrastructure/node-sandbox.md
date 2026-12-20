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

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The overlay mode is parameterised via the `overlay_mode` variable, allowing toggling with `-e overlay_mode=disabled`.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot`. This two-step approach (mount now + persist in base) ensures the SSD is available both in the current session and after reboot.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services in the live session. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** ensures Docker is installed, adds user `maynard` to the `docker` group, starts Docker, and runs an `nginx:alpine` container mapped `host:8088 → container:80`. A verification task polls `http://{{ ansible_host }}:8088` until it returns HTTP 200 (up to 10 retries, 2 s apart).

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only, no guest access) and creates a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from the workspace's `web/` subdirectory.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| EE Kanban web | 8088 | systemd |
| Samba (`smbd`) | 445 | Native |
| Docker | — | Native |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; they serve different purposes (reverse proxy vs. static Kanban board).

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — `overlayroot` hook mounts read-only base + tmpfs overlay.
2. **Kernel** — `usb-storage.quirks=174c:55aa:u` forces the ASMedia SSD to enumerate reliably.
3. **fstab** — `LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2` mounts the SSD.
4. **systemd** — `docker.service`, `smbd.service`, and `ee-kanban-web.service` start if enabled in the base image.

### Applying Changes

Because the root is ephemeral, any new service must be enabled **inside the base image** via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable myservice.service'
```

Without this step, the service will not survive a reboot.

### Drift Status

The node YAML reports `drift: none` — all defined roles match detected state. No services are currently declared in the node profile (`services.defined: []`), meaning service management is handled entirely through playbooks rather than the central inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth extended filesystem for Linux; a standard, journaling filesystem for block devices. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard commands, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy software. |
| **Samba / smbd** | A service that shares files over the SMB/CIFS protocol, allowing Linux to serve files to Windows, macOS, and other Linux clients. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages startup, dependencies, and restarts. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node; zero drift means everything matches. |
| **overlayroot-chroot** | A command that enters the read-only base image's filesystem so you can make persistent changes (e.g., enabling services) that survive reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:27 AM EST.*
