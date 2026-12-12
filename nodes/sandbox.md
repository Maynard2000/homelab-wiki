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

**Persisting changes across reboots:** Because the root is ephemeral, any service or config that must survive a reboot needs to be written into the overlay's persistent layer using `overlayroot-chroot`. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This enters the underlying read-only rootfs and enables services there, so they auto-start after each reboot.

---

## USB SSD Storage

The `setup_sandbox_ssd.yml` playbook provisions an external USB SSD for persistent data that outlives reboots:

- **Device:** `/dev/sda1` formatted as ext4 with label `ee-ssd`
- **Mount point:** `/mnt/ssd`
- **Mount options:** `defaults,noatime,nofail`
- **Persistence:** The fstab entry is written into the overlay root via `overlayroot-chroot` so it survives reboots

A companion playbook, `fix_sandbox_usb_quirk.yml`, adds a kernel USB quirk (`usb-storage.quirks=174c:55aa:u`) to `/boot/firmware/cmdline.txt` to ensure the ASMedia USB bridge is recognized correctly, then reboots to apply it.

---

## Deployed Services

### Docker & Samba (`enable_sandbox_services.yml`)

Enables and starts two core services inside the persistent overlay:

- **Docker** (`docker.service`) — container runtime for prototyping workloads
- **Samba** (`smbd.service`) — file sharing for workspace access

It also starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Kanban Web Server & Samba Share (`deploy_ee_kanban_sandbox.yml`)

Deploys an authenticated Samba share and a static web server for the EE Kanban workspace:

- **Samba share:** `[ee-workspace]` at `/srv/ee-workspace`, writable by user `maynard` only
- **Web server:** systemd unit `ee-kanban-web.service` running `python3 -m http.server` on port **8088**, serving from `/srv/ee-workspace/web`
- **Handlers:** Restarts `smbd` and reloads/starts `ee-kanban-web` on config changes

### Nginx Container (`sandbox_nginx.yml`)

Deploys a lightweight Nginx reverse proxy or static server as a Docker container:

- **Image:** `nginx:alpine` (ARM64-compatible)
- **Container name:** `nginx_sandbox`
- **Port mapping:** Host `8088` → Container `80`
- **Restart policy:** `unless-stopped`
- **Verification:** Playbook polls `http://192.168.1.99:8088` until HTTP 200 is returned (up to 10 retries, 2s delay)

> **Note:** Both the Kanban web server and Nginx container target port 8088. Only one can bind that port at a time—choose based on the active experiment.

---

## Ansible Playbook Map

| Playbook | Purpose |
|----------|---------|
| `sandbox-immutable.yml` | Configure tmpfs overlayroot |
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker, Samba, Kanban |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |
| `sandbox_nginx.yml` | Nginx container deployment |

All playbooks target `hosts: sandbox` with `become: true` (root privileges).

---

## Data Flow Summary

1. **Boot** → initramfs activates overlayroot; root is a clean tmpfs
2. **fstab** (persisted via overlayroot-chroot) mounts `/dev/sda1` at `/mnt/ssd`
3. **systemd** starts Docker and Samba (enabled in persistent layer)
4. **Docker Compose** brings up Kanban stack from `/mnt/ssd/ee-kanban`
5. **Port 8088** serves either Kanban HTML or Nginx, depending on active deployment

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition | Why It Matters Here |
|------|-----------|---------------------|
| **IaC** | Infrastructure as Code — managing servers through declarative code (Ansible playbooks, YAML) | All sandbox configuration is codified in `homelab-iac` playbooks, making it reproducible and version-controlled |
| **eMMC** | Embedded MultiMediaCard — soldered flash storage on SBCs like the Pi 4 | The 7.4G eMMC is the boot device; its small size makes the USB SSD essential for persistent data |
| **tmpfs** | Temporary File System — a filesystem that lives in RAM | The overlayroot uses tmpfs, so all root writes are RAM-backed and lost on reboot |
| **SMB** | Server Message Block — a network file-sharing protocol | Samba (`smbd`) implements SMB, allowing `maynard` to access workspace files from other machines |
| **SBC** | Single Board Computer — a complete computer built on a single circuit board (e.g., Raspberry Pi) | The Pi 4's ARM64 architecture requires verifying container image compatibility |
| **NUMA** | Non-Uniform Memory Access — memory architecture where access time depends on memory location | The Pi 4 reports two NUMA nodes, relevant for performance tuning of memory

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:11 PM EST.*
