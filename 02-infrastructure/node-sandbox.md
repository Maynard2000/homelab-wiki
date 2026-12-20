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
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlayroot-chroot |

The Nginx container runs `nginx:alpine`, maps host port `8088` to container port `80`, and uses `restart_policy: unless-stopped`. The EE Kanban web service serves static HTML from `/srv/ee-workspace/web` via Python's built-in HTTP server on port `8088`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** `maynard` only (guest access disabled)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

### Enabling Services on an Immutable Root

Because the root filesystem is read-only, enabling services requires writing into the base image via `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook uses this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This writes the systemd symlinks into the persistent base layer so services survive reboots.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Docker** and **smbd** start as enabled services.

### Key Deployment Details

- **USB quirk fix:** `fix_sandbox_usb_quirk.yml` prepends the quirk string to `/boot/firmware/cmdline.txt` using a regex guard to avoid duplication, then triggers a reboot with a 120-second timeout.
- **SSD setup:** `setup_sandbox_ssd.yml` formats `/dev/sda1` as ext4 with `-L ee-ssd -E nodiscard`, mounts it immediately, then persists the fstab entry inside the overlayroot-chroot.
- **Nginx verification:** `sandbox_nginx.yml` polls `http://{{ ansible_host }}:8088` with up to 10 retries (2-second delay) before reporting success.
- **Kanban container:** `enable_sandbox_services.yml` runs `docker compose up -d` from `/mnt/ssd/ee-kanban`.

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected reality, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code. |
| **tmpfs** | Temporary File System — a filesystem that lives in RAM; contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which blocks are no longer in use; disabled over USB (`nodiscard`) because many USB bridges don't support it. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device to work around enumeration or protocol bugs. |
| **systemd** | The init system and service manager for most modern Linux distributions. |
| **Samba (smbd)** | Software that implements SMB/CIFS networking, allowing Linux machines to share files with Windows and other systems. |
| **Docker** | A platform for running applications in isolated containers. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure systems over SSH. |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network. |
| **fstab** | File System Table — `/etc/fstab` lists filesystems to mount at boot. |
| **overlayroot-chroot** | A command that enters the persistent base image's root filesystem, allowing writes that survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:02 PM EST.*
