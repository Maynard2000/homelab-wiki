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
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban bind to port 8088. Only one can be active at a time; they serve different purposes (reverse-proxy vs. static Kanban HTML).

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Docker Workloads

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container named `nginx_sandbox` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. The `enable_sandbox_services.yml` playbook also runs `docker compose up -d` from `/mnt/ssd/ee-kanban` for the Kanban stack.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads `overlayroot` hook → mounts tmpfs overlay on read-only root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service` and `smbd.service` (enabled via `overlayroot-chroot`).

### Key Deployment Details

- **overlayroot-chroot**: Because the root is read-only, persistent config changes (fstab entries, systemd enables) must be written inside the base image using `overlayroot-chroot /bin/bash -c '...'`. This is how `setup_sandbox_ssd.yml` and `enable_sandbox_services.yml` persist their changes.
- **initramfs rebuild**: `sandbox-immutable.yml` runs `update-initramfs -u` only when the overlay config actually changes, ensuring the hook is baked in.
- **USB quirk reboot**: `fix_sandbox_usb_quirk.yml` patches `cmdline.txt` and triggers an immediate reboot (120 s timeout) to apply the kernel parameter.
- **Nginx verification**: `sandbox_nginx.yml` polls `http://{{ ansible_host }}:8088` from localhost with 10 retries at 2 s intervals before reporting success.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected reality. No services are formally defined in the profile's `services` block; container and systemd services are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem that lives in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, so changes vanish on reboot. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory by the kernel at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them; often disabled over USB. |
| **SMB / Samba** | Server Message Block protocol / its open-source Linux implementation — used for file sharing over the network. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure remote machines over SSH. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **UD** | In model filenames, likely "Unsloth Dynamic" — a quantization method. Not directly relevant to sandbox but appears in homelab model references. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:42 PM EST.*
