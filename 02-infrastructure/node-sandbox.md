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

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only rootfs using `overlayroot-chroot` — a chroot into the overlay's writable layer so changes survive reboots.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout to apply the kernel parameter.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Method |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 → 80 | Docker container |
| EE Kanban web | 8088 | systemd + Python HTTP |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container (`sandbox_nginx.yml`) runs `nginx:alpine` with `restart_policy: unless-stopped`, mapping host port 8088 to container port 80. A verification task polls `http://{{ ansible_host }}:8088` with up to 10 retries.

The EE Kanban deployment (`deploy_ee_kanban_sandbox.yml`) configures an authenticated Samba share at `/srv/ee-workspace` (user `maynard`, no guest access) and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` via `python3 -m http.server 8088`.

### Node Status

Per `profile_infra.yaml`, the sandbox node is **registered**, **active**, and shows **zero drift** — defined state matches detected state exactly. No services are formally defined in the profile (they are managed ad-hoc via playbooks), and no models are loaded.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web`.

### Operational Workflow

To patch the base OS:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, apply updates
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m
# reboot to re-enable immutability
```

All other configuration (SSD setup, USB quirk, service enablement) is idempotent and safe to re-run. The `overlayroot-chroot` pattern is used whenever a change must persist across reboots — it writes into the overlay's persistent layer rather than the ephemeral RAM disk.

### Network Access

The sandbox is reachable via SSH on its configured port (from inventory). The primary exposed service port is **8088**, serving either the Nginx container or the Kanban static site depending on which playbook was last applied.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, enabling immutability. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory at boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard commands, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces specific USB device behavior (here, `u` = ignore UAS driver, use standard USB storage). |
| **fstab** | `/etc/fstab` — the file listing filesystems to mount at boot. |
| **Samba / smbd** | A service that provides file sharing over SMB/CIFS protocol (Windows file-sharing standard). |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **`overlayroot-chroot`** | A command that opens a chroot into the overlay

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:04 AM EST.*
