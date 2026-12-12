# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `agx-orin` or `maynard-Z170N-Gaming-5`. Its defining feature is an **immutable root filesystem** backed by `overlayroot`—every reboot wipes all changes, making it ideal for disposable, reproducible experiments.

---

## Hardware & Identity

| Property | Value |
|----------|-------|
| Node | `sandbox` (`192.168.1.99`) |
| Model | Raspberry Pi 4 Model B Rev 1.5 |
| Architecture | aarch64 (ARM64) |
| CPU | Cortex-A72, 4 cores @ 1800 MHz |
| Network | eth0 @ 1000 Mb/s (`bcmgenet`) |
| Storage | 7.4G eMMC (`mmcblk0`) + zram0 |
| Probed | 2026-12-10T06:30:42Z |

**Key Constraint:** Always verify container images support `linux/arm64` before deploying here.

---

## Role in the Homelab

| Role | Purpose |
|------|---------|
| `staging-worker` | Pre-production testing ground |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable overlayroot node |

**Status:** Active, no drift detected. No services formally defined in `profile_infra.yaml`—this node operates as an ad-hoc experimentation target.

---

## Immutable Root

The `sandbox-immutable.yml` playbook configures the node's root filesystem as a **tmpfs overlay**, meaning all writes go to RAM and are discarded on reboot. This makes the node self-healing and ideal for testing.

**How it works:**

- **Package:** `overlayroot` (installed via apt)
- **Config:** `/etc/overlayroot.conf` sets `overlayroot="tmpfs:size=1536m"`
- **Initramfs:** Rebuilt with `update-initramfs -u` so the overlay hook activates at boot
- **To update base OS:** Run with `-e overlay_mode=disabled`, reboot, patch, then re-enable

---

## Persistent Storage: USB SSD

Because the root filesystem is ephemeral, persistent data lives on a USB-attached SSD mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles this:

- **Format:** `/dev/sda1` as ext4, labeled `ee-ssd`, with `nodiscard` (avoids TRIM on USB bridge)
- **Mount:** `LABEL=ee-ssd` → `/mnt/ssd` with `defaults,noatime,nofail`
- **Persistence:** The fstab entry is written *inside* the overlayroot chroot so it survives reboots

A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve an ASMedia USB bridge enumeration issue, then reboots.

---

## Deployed Services

### Docker & Samba (Persistent)

The `enable_sandbox_services.yml` playbook enables `docker` and `smbd` inside the read-only rootfs using `overlayroot-chroot`, then starts them immediately. This ensures both services are enabled at boot even with the overlay.

### EE Kanban Workspace

The `deploy_ee_kanban_sandbox.yml` playbook sets up a lightweight project workspace:

- **Samba share:** `[ee-workspace]` at `/srv/ee-workspace`, authenticated as user `maynard`, writable
- **Web server:** A systemd unit `ee-kanban-web.service` runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`
- **Port:** `8088` (HTTP)

### Nginx Container

The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container via Docker:

- **Container name:** `nginx_sandbox`
- **Port mapping:** `8088:80` (host → container)
- **Restart policy:** `unless-stopped`
- **Verification:** Playbook polls `http://<host>:8088` until HTTP 200

> **Note:** Port `8088` is shared between the Kanban web server and the Nginx container. Only one can bind at a time—use whichever is needed.

---

## Ansible Playbook Map

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | USB quirk + reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| `sandbox_nginx.yml` | Nginx container deployment |

All playbooks target `hosts: sandbox` with `become: true`. The inventory connection must be SSH (never `local`) per lessons learned.

---

## Data Flow Summary

1. **Boot** → overlayroot mounts tmpfs overlay; eMMC base is read-only
2. **fstab** → USB SSD mounts at `/mnt/ssd` (persisted via overlayroot-chroot)
3. **Services** → Docker and Samba start; Kanban web serves on `:8088`
4. **Reboot** → All root changes vanish; SSD data persists; services re-enable from persisted config

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | All sandbox configs are declarative Ansible playbooks in `~/homelab-iac` |
| **CI/CD** | Continuous Integration / Continuous Delivery | Sandbox validates pipelines before production promotion |
| **tmpfs** | Temporary File System (in RAM) | The overlayroot mode uses tmpfs—writes are fast but volatile |
| **eMMC** | Embedded MultiMediaCard | The Pi's onboard 7.4G flash storage (read-only base image) |
| **ext4** | Fourth Extended Filesystem | SSD format choice—reliable, journaling, widely supported |
| **TRIM** | (ATA) TRIM command | Disabled (`nodiscard`) because USB bridges often don't support it |
| **SMB / Samba** | Server Message Block protocol | Provides file sharing so the workspace is accessible from other machines |
| **SSH** | Secure Shell | Required connection method for Ansible—never use `local` against this node |
| **NUMA** | Non-Uniform Memory Access | Pi 4 reports 2 NUMA nodes (firmware artifact); all 4 cores share memory |
| **zram** | Compressed RAM block device | Swap-in-RAM; useful on the Pi where eMMC wear is a concern |
| **ARM64 / aarch64** | 64-bit ARM architecture | Container images must explicitly support this architecture |
| **fstab** | File System Table | `/etc/fstab` controls boot-time mounts; persisted via overlayroot-chroot |
| **initramfs** | Initial RAM Filesystem | Must be rebuilt after overlayroot config changes so the hook loads at boot |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:03 PM EST.*
