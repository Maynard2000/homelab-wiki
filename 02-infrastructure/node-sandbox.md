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

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file is annotated with instructions for base-OS updates.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only root using `overlayroot-chroot` — a chroot wrapper that writes into the overlay's upper layer so the mount survives across reboots.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and triggers a reboot (120 s timeout) to apply the kernel parameter.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** installs Docker, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapping host port **8088** → container port **80**. A post-deploy health check polls `http://<host>:8088` until HTTP 200 is returned (10 retries, 2 s delay).

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard`, masks `0664`/`0775`) and creates a systemd unit `ee-kanban-web.service` that runs `python3 -m http.server 8088` from the workspace's `web/` directory.

### Services & Ports

| Service | Port | Unit / Method |
|---|---|---|
| Nginx (Docker) | 8088 | `docker_container` |
| EE Kanban web | 8088 | `ee-kanban-web.service` |
| Samba (smbd) | 445 | systemd, enabled |
| Docker | — | systemd, enabled |

> **Note:** Nginx and EE Kanban web both bind port 8088. Only one can be active at a time; the other must be stopped or remapped.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — overlayroot hook mounts tmpfs overlay on read-only SD card base.
2. **Kernel** — `usb-storage.quirks=174c:55aa:u` ensures ASMedia SSD enumerates reliably.
3. **systemd** — `docker.service` and `smbd.service` start (enabled in persistent layer).
4. **fstab** — `LABEL=ee-ssd` mounts at `/mnt/ssd` with `noatime,nofail`.
5. **Docker Compose** — `ee-kanban` stack starts from `/mnt/ssd/ee-kanban`.

### Applying Changes

Because the root is ephemeral, any manual change is lost on reboot. To make a change permanent:

```bash
# Write into the persistent overlay layer
overlayroot-chroot /bin/bash -c '<your command>'
```

To update the base OS image:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, patch, then re-enable
ansible-playbook sandbox-immutable.yml
```

### Drift Status

The node YAML confirms **zero drift**: all three roles are defined and detected, status is `active` across defined/detected/future states, and no services are registered in the profile (services are managed ad-hoc via playbooks rather than declared in `profile_infra.yaml`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable tmpfs overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth extended filesystem for Linux; a standard, journaled filesystem for storage devices. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard commands, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **Samba (smbd)** | A free reimplementation of SMB/CIFS networking protocols, allowing Linux to share files and printers with Windows and other systems. |
| **fstab** | `/etc/fstab` — a system file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:58 PM EST.*
