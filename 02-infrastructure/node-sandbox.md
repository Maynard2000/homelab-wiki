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
| `deploy_ee_kanban_sandbox.yml` | Samba share & Kanban web |

### Key Playbook Details

**`sandbox-immutable.yml`** — Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file is annotated with instructions for base-OS updates.

**`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only rootfs using `overlayroot-chroot`.

**`fix_sandbox_usb_quirk.yml`** — Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and triggers a reboot (120 s timeout) to apply the kernel parameter.

**`enable_sandbox_services.yml`** — Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** — Installs `docker.io`, adds user `maynard` to the `docker` group, pulls `nginx:alpine`, and runs it as container `nginx_sandbox` with port mapping `8088→80`. Verifies HTTP 200 response with retries.

**`deploy_ee_kanban_sandbox.yml`** — Configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that serves static HTML via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd unit |
| Samba (`smbd`) | 445 | systemd service |
| Docker | — | systemd service |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; the other must be stopped or remapped.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — `overlayroot` hook mounts read-only base + tmpfs overlay.
2. **Kernel** — `usb-storage.quirks=174c:55aa:u` ensures SSD enumerates reliably.
3. **fstab** — `LABEL=ee-ssd` mounts at `/mnt/ssd` (persisted via `overlayroot-chroot`).
4. **systemd** — Docker, smbd, and `ee-kanban-web` start if enabled.

### Applying Changes

Because the root is ephemeral, persistent configuration changes must be written inside the overlay's persistent layer using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable <service>'
```

For fstab edits or package installs that must survive reboot, the same pattern applies. Alternatively, disable the overlay, make changes, and re-enable.

### Drift Status

The node reports **zero drift** — all three defined roles are detected and active. No services are formally registered in the node YAML (`services.defined: []`), meaning service state is managed entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally clean them; often disabled over USB. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (Windows file-sharing standard). |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure them. |
| **`overlayroot-chroot`** | A command that enters the persistent overlay's chroot environment, allowing changes to survive reboot. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:28 PM EST.*
