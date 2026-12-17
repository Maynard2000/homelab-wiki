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

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then runs `update-initramfs -u` so the hook activates at boot. The config file is annotated with instructions for base-OS patching.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a critical step since direct writes to `/etc/fstab` would be lost on reboot.

**Service Enablement** (`enable_sandbox_services.yml`): Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, ensuring services start automatically after reboot. Then starts both services in the live session.

**Nginx Container** (`sandbox_nginx.yml`): Deploys `nginx:alpine` via Docker with port mapping `8088:80`. Adds user `maynard` to the `docker` group. Includes a health-check loop that polls `http://<host>:8088` until HTTP 200 is returned.

**EE Kanban** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]`) at `/srv/ee-workspace` restricted to user `maynard`. Creates a systemd unit `ee-kanban-web.service` running `python3 -m http.server 8088` from the workspace web directory.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | `8088` | Container |
| EE Kanban Web | `8088` | systemd |
| Samba (`smbd`) | `445` | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; the other must be stopped or remapped.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, creating a tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** mounts `/mnt/ssd` via the persisted fstab entry (`LABEL=ee-ssd`).
4. **systemd** starts enabled services: `docker`, `smbd`, and any custom units like `ee-kanban-web`.

### Applying Changes

Because the root is ephemeral, all persistent changes must be written into the base image via `overlayroot-chroot`:

```bash
# Example: persist a new fstab entry
overlayroot-chroot /bin/bash -c 'echo "..." >> /etc/fstab'
```

To patch the base OS itself:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# Reboot, make changes, then re-enable:
ansible-playbook sandbox-immutable.yml
```

### Drift Status

The node reports **zero drift** — all three defined roles are detected and active. No services are formally defined in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative node registration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding all changes on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth extended filesystem for Linux; a standard journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | Software that provides file-sharing services over SMB/CIFS protocol, allowing Linux to share files with Windows and other systems. |
| **Docker** | A platform for running applications in lightweight containers, isolated from the host system. |
| **Ansible** | An automation tool that configures and deploys systems using YAML-defined playbooks. |
| **overlayroot-chroot** | A command that runs a shell inside the read-only base image (not the live overlay), allowing persistent changes to survive reboots. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying software. |
| **SMB/CIFS** | Server Message Block / Common Internet File

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:47 AM EST.*
