# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

---

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, immediate mounting, and persistence:

- **Format**: `ext4` with `-L ee-ssd -E nodiscard` (discard disabled for USB bridge compatibility)
- **Mount options**: `defaults,noatime,nofail`
- **Persistence**: The fstab entry is written inside the overlayroot-chroot so it survives reboots

A companion playbook `fix_sandbox_usb_quirk.yml` adds `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` to resolve a USB enumeration issue with the ASMedia bridge, followed by an automatic reboot.

### Service Persistence Workaround

Because the root filesystem is read-only, standard `systemctl enable` calls fail. The `enable_sandbox_services.yml` playbook works around this by using `overlayroot-chroot` to run `systemctl enable` inside the persistent layer:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures Docker and Samba start automatically on every boot despite the immutable root.

### Deployed Services

| Service | Port | Method |
|---------|------|--------|
| Docker | — | `docker.io` package |
| Samba (`smbd`) | 445 | System service |
| EE Kanban Web | 8088 | systemd + Python HTTP |
| Nginx (container) | 8088→80 | Docker `nginx:alpine` |

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share (`[ee-workspace]`) at `/srv/ee-workspace` restricted to user `maynard`, and deploys a static web server via systemd (`ee-kanban-web.service`) serving Kanban HTML on port 8088.

The `sandbox_nginx.yml` playbook deploys an Nginx Alpine container with port mapping `8088:80`, adds user `maynard` to the `docker` group, and verifies HTTP 200 response with retries.

---

## Deployment & Wiring

### Playbook Execution Order

| # | Playbook | Purpose |
|---|----------|---------|
| 1 | `sandbox-immutable.yml` | Install & configure overlayroot |
| 2 | `fix_sandbox_usb_quirk.yml` | USB quirk + reboot |
| 3 | `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| 4 | `enable_sandbox_services.yml` | Enable Docker & Samba persistently |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container deployment |

### Ports

| Port | Service | Protocol |
|------|---------|----------|
| 445 | Samba (smbd) | TCP |
| 8088 | Kanban web / Nginx | HTTP |

### Systemd Units

- **`ee-kanban-web.service`** — Runs `python3 -m http.server 8088` from `/srv/ee-workspace/web` as user `maynard`, with `Restart=always` and `WantedBy=multi-user.target`.
- **`docker.service`** — Standard Docker daemon, enabled via overlayroot-chroot.
- **`smbd.service`** — Samba daemon, enabled via overlayroot-chroot.

### Key Operational Notes

- All root filesystem changes are lost on reboot. Persistent state must live on `/mnt/ssd`.
- The `nofail` mount option prevents boot hangs if the USB SSD is disconnected.
- Docker containers should store their data volumes under `/mnt/ssd` to survive reboots.
- The node has no defined services in `profile_infra.yaml` — services are managed ad-hoc via playbooks rather than declarative state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **overlayroot** | A Debian/Ubuntu mechanism that mounts a read-only root filesystem with a writable RAM-backed overlay on top. All writes go to the overlay and are lost on reboot. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — data disappears on power loss or reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during boot to prepare the real root filesystem (e.g., mounting drivers, activating overlayroot). |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **USB quirk** | A kernel parameter that forces special handling for a specific USB device (by vendor:product ID) to work around hardware bugs. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the Windows file-sharing standard). `smbd` is the daemon. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages startup, dependencies, and restarts of services. |
| **drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that test and deploy code changes. |
| **ASMedia** | A chipset manufacturer; here refers to the USB-to-SATA bridge chip in the enclosure holding the SSD. |
| **nofail** | A mount option meaning "don't panic if this device is missing" — the boot continues without it. |
| **noatime** | A mount option that skips updating file access timestamps, reducing write overhead. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:50 AM EST.*
