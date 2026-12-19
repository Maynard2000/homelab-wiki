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
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share & Kanban web |

### Key Playbook Details

**`sandbox-immutable.yml`** — Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The overlay mode is parameterized via the `overlay_mode` variable, allowing toggling to `disabled` for maintenance windows.

**`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. It creates `/mnt/ssd`, mounts the drive immediately, then persists the fstab entry inside the read-only rootfs using `overlayroot-chroot` — a chroot into the overlay's writable layer so the change survives until the next reboot, at which point it must be re-applied or baked into the base image.

**`fix_sandbox_usb_quirk.yml`** — Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout.

**`enable_sandbox_services.yml`** — Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** — Installs `docker.io`, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapping host port **8088** → container port **80**. A verification task polls the endpoint until HTTP 200 is returned.

**`deploy_ee_kanban_sandbox.yml`** — Configures an authenticated Samba share (`[ee-workspace]`) at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit `ee-kanban-web.service` that serves static HTML via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| EE Kanban Web | 8088 | systemd |
| Samba (`smbd`) | 445 | Native |
| Docker | — | Native |

> **Note:** Both Nginx and EE Kanban Web target port 8088. Only one can bind at a time; the active service depends on which was deployed last.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — `overlayroot` hook mounts tmpfs overlay on root.
2. **Kernel** — USB quirk in `cmdline.txt` ensures ASMedia SSD enumerates reliably.
3. **systemd** — Standard targets start; `fstab` entry mounts `/mnt/ssd` (if persisted in base image).
4. **Services** — Docker, Samba, and any Kanban web service start if enabled.

### Operational Notes

- **Base image updates** require disabling the overlay, rebooting, applying changes, then re-enabling.
- **fstab persistence** for the SSD mount must be baked into the base image or re-applied via `overlayroot-chroot` after each reboot, since the root resets.
- **Docker containers** run from `/mnt/ssd` paths to survive reboots; container state is not persisted in the root overlay.
- The node has **no registered services** in `profile_infra.yaml` (`services.defined: []`), meaning no systemd units are tracked at the infrastructure-profile level — service management is entirely playbook-driven.

### Drift Status

| Field | Value |
|---|---|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | none |

The sandbox is fully aligned with its declared intent — no configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use; `nodiscard` disables it, common over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the protocol Windows uses for file sharing). `smbd` is the daemon. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:11 PM EST.*
