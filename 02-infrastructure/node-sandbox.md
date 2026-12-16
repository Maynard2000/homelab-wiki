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
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Docker Nginx container |

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, and persists the fstab entry inside the read-only rootfs using `overlayroot-chroot`.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and triggers a reboot (120 s timeout) to apply the kernel parameter.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image, then starts both services. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

**`sandbox_nginx.yml`** installs Docker, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapping host port `8088` → container port `80`. A verification task polls `http://<host>:8088` until HTTP 200.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Samba (`smbd`) | 445 | Native |
| Docker | — | Native |
| Nginx container | 8088→80 | Docker |
| EE Kanban web | 8088 | systemd |

> **Note:** Both the Nginx container and EE Kanban web service target port 8088. Only one can bind at a time; they are mutually exclusive workloads.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — `overlayroot` hook mounts tmpfs overlay on read-only base.
2. **Kernel** — `usb-storage.quirks=174c:55aa:u` ensures SSD enumerates reliably.
3. **systemd** — `docker.service` and `smbd.service` start (enabled in base image).
4. **fstab** — `LABEL=ee-ssd` mounts at `/mnt/ssd` with `nofail` (boot continues if SSD absent).
5. **Docker Compose** — `ee-kanban` stack starts from `/mnt/ssd/ee-kanban` (manual or scripted).

### Applying Changes

Because the root is ephemeral, all persistent configuration changes must be written into the base image via `overlayroot-chroot`. The standard workflow:

```bash
# Disable overlay, reboot, make changes, re-enable
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# ... SSH in, patch base image ...
ansible-playbook sandbox-immutable.yml  # re-enable overlay
```

### Drift Status

The node reports **zero drift** — all three defined roles are detected and active. No services are formally registered in the node profile (`services.defined: []`), meaning Docker containers and systemd units are managed outside the central service registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding all changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem for Linux; a standard journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard commands, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to fix enumeration or protocol issues. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **Samba (smbd)** | A service that provides file sharing over the SMB/CIFS protocol, allowing Linux machines to share files with Windows, macOS, and other Linux hosts. |
| **fstab** | `/etc/fstab` — a system file listing filesystems to mount at boot. |
| **nofail** | An fstab mount option that lets boot continue even if the device is missing. |
| **systemd** | The init system and service manager for most modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means reality matches intent. |
| **overlayroot-chroot** | A command that enters the persistent base image's filesystem namespace, allowing edits that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:51 AM EST.*
