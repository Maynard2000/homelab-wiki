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

Because the root resets on reboot, persistent system changes must be written into the **base image** using `overlayroot-chroot`. This command enters the underlying read-only filesystem so edits survive across reboots. The `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` playbooks both use this pattern — for example, enabling `docker.service` and `smbd.service`, or appending the SSD fstab entry — by wrapping commands in:

```
overlayroot-chroot /bin/bash -c '<persistent change>'
```

### Services & Ports

| Service | Port | Method |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd + Python `http.server` |
| Samba (`smbd`) | 445 | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`. The Kanban web server runs as a systemd unit (`ee-kanban-web.service`) serving static HTML from `/srv/ee-workspace/web` on port 8088.

> **Note:** Both Nginx and the Kanban web server target port 8088. Only one can bind at a time; the other must be stopped or the port reassigned.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted in the base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

**Immutable root setup** (`sandbox-immutable.yml`):

1. Install `overlayroot` via apt.
2. Write `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`.
3. Run `update-initramfs -u` to activate the hook.

**SSD provisioning** (`setup_sandbox_ssd.yml`):

1. Format `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`.
2. Mount immediately at `/mnt/ssd`.
3. Persist the fstab entry inside the base image via `overlayroot-chroot`.

**USB quirk** (`fix_sandbox_usb_quirk.yml`):

1. Prepend `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt`.
2. Reboot (120 s timeout) to apply.

**Service enablement** (`enable_sandbox_services.yml`):

1. Enable `docker.service` and `smbd.service` via `overlayroot-chroot`.
2. Start both services immediately.
3. Launch the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Drift Status

The node reports **zero drift** — all three defined roles are detected and active. No services are formally registered in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — a standard, journaling Linux filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, helping maintain performance. Disabled here (`nodiscard`) because USB-connected SSDs may not support it reliably. |
| **fstab** | `/etc/fstab` — the Linux file that tells the system which storage devices to mount and where, at boot time. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files and printers over SMB/CIFS (the Windows file-sharing protocol). `smbd` is the daemon that handles file-sharing requests. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device, often to work around enumeration or protocol issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:29 PM EST.*
