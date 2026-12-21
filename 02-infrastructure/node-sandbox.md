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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

All sandbox configuration is managed through Ansible playbooks in `~/homelab-iac`:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format USB SSD, mount & persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk to cmdline.txt |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs via `update-initramfs -u`. The config file is annotated with instructions for base-OS patching.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `-E nodiscard` option. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the overlay using `overlayroot-chroot` so the mount survives reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

**Service Enablement** (`enable_sandbox_services.yml`): Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**Nginx Container** (`sandbox_nginx.yml`): Installs `docker.io`, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapping host port **8088** to container port 80. Includes a health-check loop that polls `http://<host>:8088` until HTTP 200.

**EE Kanban Deployment** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]`) at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Unit / Method |
|---|---|---|
| Nginx (container) | 8088 | Docker `nginx_sandbox` |
| EE Kanban web | 8088 | `ee-kanban-web.service` |
| Samba (smbd) | 445 | `smbd.service` |
| Docker | — | `docker.service` |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the other must be stopped or remapped before use.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook — root becomes a tmpfs overlay.
2. **Kernel** reads `/boot/firmware/cmdline.txt` including the USB quirk.
3. **systemd** mounts `/mnt/ssd` from the persisted fstab entry (written via `overlayroot-chroot`).
4. **Services** start: Docker, Samba, and any enabled units.

### Applying Configuration

Run playbooks in dependency order:

```bash
# 1. Fix USB enumeration (requires reboot)
ansible-playbook fix_sandbox_usb_quirk.yml

# 2. Make root immutable (requires reboot)
ansible-playbook sandbox-immutable.yml

# 3. Format and persist the SSD
ansible-playbook setup_sandbox_ssd.yml

# 4. Enable services inside the overlay
ansible-playbook enable_sandbox_services.yml

# 5. Deploy workloads
ansible-playbook sandbox_nginx.yml
ansible-playbook deploy_ee_kanban_sandbox.yml
```

### Updating the Base OS

Because the root is ephemeral, OS patches require a temporary overlay disable:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# Reboot, apply patches manually or via playbook
ansible-playbook sandbox-immutable.yml  # re-enable overlay
```

### Drift & Registration

The node currently shows `registered: false` and `detected: unreachable` in the profile. Once the node is online and discovered, the `detected` roles should populate with `staging-worker`, `ci-sandbox`, and `immutable-debian-sandbox`, and drift should resolve to `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary file system — a filesystem that lives in RAM, offering fast reads/writes but losing data on power-off. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the base image immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel flag that works around device-specific bugs in

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:43 PM EST.*
