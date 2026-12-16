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

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file includes inline documentation explaining the disable-patch-re-enable workflow.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot`. This two-step approach (mount now + persist in base) ensures the SSD is available both in the current session and after reboot.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services in the live overlay. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | 445 | System service |
| Docker | 2375 | System service |

The Nginx container (`sandbox_nginx.yml`) runs `nginx:alpine` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. A verification task polls `http://<host>:8088` with up to 10 retries.

The EE Kanban deployment (`deploy_ee_kanban_sandbox.yml`) configures an authenticated Samba share at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit (`ee-kanban-web.service`) that serves static HTML from `/srv/ee-workspace/web` via `python3 -m http.server 8088`.

### Node Status

Per `profile_infra.yaml`, the sandbox is **registered**, **active**, and shows **zero drift** — defined state matches detected state exactly. No services are formally registered in the node YAML's service list, and no models are loaded.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **fstab** mounts `LABEL=ee-ssd` at `/mnt/ssd` with `noatime,nofail`.
4. **systemd** starts Docker and Samba (enabled in the base image via `overlayroot-chroot`).
5. **Docker Compose** brings up the `ee-kanban` stack from `/mnt/ssd/ee-kanban`.

### Operational Workflow

To patch the base OS (e.g., install a new package permanently):

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot — root is now read-write
ssh sandbox reboot

# 3. Make changes (apt install, config edits)
ssh sandbox

# 4. Re-enable overlay
ansible-playbook sandbox-immutable.yml

# 5. Reboot — changes are now baked into the base image
ssh sandbox reboot
```

### Network Access

The sandbox is reachable via SSH on its inventory-defined port. The Nginx/Kanban web server is accessible on **port 8088**. Samba shares are available on the standard SMB ports for file access from other lab machines.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for hard drives and SSDs. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel parameter that forces specific USB behavior (like using the `usb-storage` driver instead of `uas`) for a device identified by vendor:product ID. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying software. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS protocols, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **fstab** | Filesystem Table — `/etc/fstab` lists filesystems to mount automatically at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:38 PM EST.*
