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
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only rootfs using `overlayroot-chroot` — a chroot into the overlay's writable layer so the change survives until the next reboot, at which point it must be re-applied or baked into the base image.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and triggers a reboot (120 s timeout) to apply the kernel parameter.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** installs `docker.io`, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapping host port **8088** to container port 80. A verification step polls `http://<host>:8088` until it returns HTTP 200.

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| ee-kanban-web | 8088 | systemd |
| Samba (smbd) | 139/445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and ee-kanban-web target port 8088. Only one can bind at a time; they are likely used in separate deployment phases.

---

## Deployment & Wiring

### Boot Sequence

1. Pi boots from SD card with read-only base image.
2. Initramfs hook (installed by `overlayroot`) mounts a 1536 MB tmpfs overlay.
3. Kernel applies `usb-storage.quirks=174c:55aa:u`, enumerating the ASMedia SSD.
4. `fstab` entry mounts `LABEL=ee-ssd` at `/mnt/ssd` (if persisted in base image).
5. systemd starts enabled services (Docker, smbd, ee-kanban-web).

### systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, executes `python3 -m http.server 8088` from the workspace web directory, and is configured with `Restart=always` and `WantedBy=multi-user.target`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected roles, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents are lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (tmpfs or disk) on top of a read-only root filesystem, discarding all changes at reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which blocks are no longer in use so it can internally erase them. `nodiscard` disables this, often used over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces special handling of a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **Samba (smbd)** | An open-source implementation of SMB/CIFS networking, allowing Linux machines to share files and printers with Windows and other systems. |
| **fstab** | `/etc/fstab` — the Linux file that declares which storage devices mount where at boot. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Ansible playbook** | A YAML file defining a set of tasks to automate configuration management across remote hosts. |
| **Drift** | The difference between declared intent (defined state) and actual observed state (detected state) on a node. Zero drift means the system matches its specification exactly. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:06 AM EST.*
