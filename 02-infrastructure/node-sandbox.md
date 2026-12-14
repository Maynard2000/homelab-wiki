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
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file is annotated with instructions for base-OS updates.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry *inside the overlayroot chroot* so the mount survives reboots.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` (idempotent regex guard) and triggers a reboot with a 120-second timeout.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services and launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** ensures Docker is installed, adds user `maynard` to the `docker` group, starts Docker, and runs an `nginx:alpine` container mapping host port **8088** to container port **80**. A verification step polls `http://<host>:8088` until HTTP 200 is returned (10 retries, 2-second delay).

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only, no guest access) and creates a systemd unit `ee-kanban-web.service` that serves static Kanban HTML via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| ee-kanban-web | 8088 | systemd |
| Docker | — | systemd |
| Samba (smbd) | 139/445 | systemd |

> **Note:** Both Nginx and ee-kanban-web target port 8088. Only one can bind at a time; the active service depends on deployment order.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only root.
2. **Kernel** reads `cmdline.txt` → applies USB quirk for ASMedia device.
3. **systemd** mounts `/mnt/ssd` via fstab entry (persisted in overlay).
4. **systemd** starts `docker`, `smbd`, and `ee-kanban-web` (enabled in overlay).

### Applying Changes

All playbooks target `hosts: sandbox` with `become: true`. Typical workflow:

```bash
# First-time immutable setup
ansible-playbook playbooks/sandbox-immutable.yml

# Attach and format SSD
ansible-playbook playbooks/fix_sandbox_usb_quirk.yml   # reboots
ansible-playbook playbooks/setup_sandbox_ssd.yml

# Enable services & deploy workloads
ansible-playbook playbooks/enable_sandbox_services.yml
ansible-playbook playbooks/deploy_ee_kanban_sandbox.yml
```

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles are detected, status is `active`, and no services are defined at the profile level (services are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu mechanism that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root. |
| **ext4** | Fourth Extended filesystem — a standard, journaling Linux filesystem. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (here, ensuring the ASMedia SSD enumerates reliably). |
| **systemd** | The init system and service manager used by most modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the protocol Windows uses for file sharing). |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node; zero drift means reality matches intent. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **`overlayroot-chroot`** | A command that enters the persistent overlay's chroot environment, allowing

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:43 PM EST.*
