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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web bind to port **8088** — they cannot run simultaneously. The Nginx container (`nginx_sandbox`) uses `nginx:alpine` with `restart_policy: unless-stopped`. The Kanban web service runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only, no guest access
- **Permissions:** `0664` file / `0775` directory masks

### Docker & Service Persistence

Because the root is read-only, Docker and Samba are enabled inside the persistent base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the systemd symlinks into the underlying read-only rootfs so services survive reboots. The `enable_sandbox_services.yml` playbook also starts the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting tmpfs overlay on the SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base image |
| 5 | `sandbox_nginx.yml` / `deploy_ee_kanban_sandbox.yml` | Deploy web services |

### Updating the Base OS

Since the root is immutable, OS updates require a deliberate workflow:

1. Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`
2. Reboot — the system now boots with a writable root
3. Apply patches (`apt upgrade`, etc.)
4. Re-run `sandbox-immutable.yml` with default `overlay_mode=tmpfs:size=1536m`
5. Reboot — changes are now baked into the base image

### Node Status

The sandbox is **registered**, **active**, and shows **zero drift** between defined and detected state. No LLM models are loaded on this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem that lives in RAM. Data is fast but lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — a standard, reliable Linux filesystem for storage devices. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which data blocks are no longer in use. `nodiscard` disables this, often needed over USB where TRIM isn't reliably supported. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or compatibility issues. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **Samba (smbd)** | A service that lets Linux machines share files over the network using the SMB protocol (the same protocol Windows uses for file sharing). |
| **systemd** | The init system and service manager on most modern Linux distributions — it starts, stops, and monitors background services. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML configuration file. |
| **drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the system matches its intended config exactly. |
| **overlayroot-chroot** | A command that lets you run commands inside the underlying read-only base image, bypassing the temporary overlay — used to persist changes across reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:50 PM EST.*
