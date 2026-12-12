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

**Persisting changes across reboots** requires writing into the base image via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

---

## Deployed Services & Playbooks

### USB SSD Setup (`setup_sandbox_ssd.yml`)

An ASMedia USB SSD is formatted and mounted at `/mnt/ssd` for persistent storage that survives reboots:

- **Filesystem:** ext4, label `ee-ssd`, `nodiscard` (avoids wear on flash)
- **Mount options:** `defaults,noatime,nofail`
- **Persistence:** fstab entry written into the base image via `overlayroot-chroot`

### USB Quirk Fix (`fix_sandbox_usb_quirk.yml`)

The Pi's kernel needs a quirk for the ASMedia bridge (`174c:55aa`) to reliably enumerate the USB SSD. The playbook appends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots.

### Docker & Samba (`enable_sandbox_services.yml`)

Enables `docker` and `smbd` (Samba daemon) inside the persistent base image, then starts them immediately. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Nginx Container (`sandbox_nginx.yml`)

Deploys a lightweight `nginx:alpine` container for HTTP testing:

- **Host port:** 8088 → **Container port:** 80
- **Restart policy:** `unless-stopped`
- **Verification:** Ansible polls `http://192.168.1.99:8088` until HTTP 200

### EE Kanban Web + Samba Share (`deploy_ee_kanban_sandbox.yml`)

Sets up a Kanban board workspace:

- **Samba share:** `[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only
- **Web server:** systemd unit `ee-kanban-web.service` runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`
- **Handlers:** Restarts `smbd` and reloads/starts `ee-kanban-web` on config change

---

## Port Map

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | Nginx / EE Kanban web | HTTP |
| 445 | Samba (`smbd`) | SMB |

---

## Data Flow & Wiring

1. **Ansible control node** (typically `maynard-Z170N-Gaming-5`) connects via SSH to `192.168.1.99`.
2. Playbooks in `~/homelab-iac/playbooks/` target `hosts: sandbox`.
3. Persistent data lives on the USB SSD at `/mnt/ssd`; ephemeral data lives in the tmpfs overlay.
4. Docker containers run from the SSD-backed compose files, ensuring container images and volumes survive reboots.
5. The node is **not** in the production service mesh—no ports are advertised to other nodes beyond direct LAN access.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| IaC | Infrastructure as Code | All sandbox configs are declarative Ansible playbooks in `homelab-iac` |
| tmpfs | Temporary File System (RAM-backed) | The overlayroot uses tmpfs so writes vanish on reboot |
| eMMC | Embedded MultiMediaCard | The Pi's onboard 7.4G flash storage (base OS lives here) |
| SSD | Solid-State Drive | USB-attached persistent storage at `/mnt/ssd` |
| SMB | Server Message Block | Protocol used by Samba for file sharing from the sandbox |
| fstab | File System Table | Linux config listing mounts; persisted via `overlayroot-chroot` |
| initramfs | Initial RAM Filesystem | Must be rebuilt after overlayroot install so the hook loads at boot |
| ARM64 / aarch64 | 64-bit ARM architecture | Container images must be built for this arch, not x86 |
| NUMA | Non-Uniform Memory Access | Pi 4 reports two NUMA nodes (CPU topology detail) |
| zram | Compressed RAM Block Device | Swap-like compressed memory; shows as 0B until used |
| CI/CD | Continuous Integration / Continuous Deployment | Sandbox validates pipelines before production promotion |
| SMBD | Samba Daemon | The `smbd` process providing SMB file shares |
| ext4 | Fourth Extended Filesystem | Journaling Linux filesystem used on the USB SSD |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:46 AM EST.*
