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
| Nginx (`nginx:alpine`) | 8088→80 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd service |
| Docker | — | systemd service |

The Nginx container runs with `restart_policy: unless-stopped` and is verified post-deploy via an HTTP 200 check on port 8088. The EE Kanban web server serves static HTML from `/srv/ee-workspace/web` under user `maynard`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. Guest access is disabled.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes (fstab entries, enabled services) must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This chroots into the read-only base layer and modifies it directly, ensuring changes survive the next reboot.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` (persisted in base image) and mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts `docker.service`, `smbd.service`, and `ee-kanban-web.service`.

### systemd Units

The `ee-kanban-web.service` is deployed by `deploy_ee_kanban_sandbox.yml`:

- **Type:** simple
- **User:** `maynard`
- **WorkingDirectory:** `/srv/ee-workspace/web`
- **ExecStart:** `/usr/bin/python3 -m http.server 8088`
- **Restart:** always
- **WantedBy:** `multi-user.target`

### Playbook Execution Order

For a fresh sandbox build, run in sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `setup_sandbox_ssd.yml` — format, mount, persist fstab
3. `sandbox-immutable.yml` — overlayroot config + initramfs rebuild
4. `enable_sandbox_services.yml` — Docker & Samba via `overlayroot-chroot`
5. `sandbox_nginx.yml` — Nginx container on port 8088
6. `deploy_ee_kanban_sandbox.yml` — Samba share + Kanban web service

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services: defined: []`), as they are managed ad-hoc via playbooks rather than declared in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile — data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard Linux filesystem format. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, helping maintain performance. |
| **fstab** | Filesystem Table — `/etc/fstab` lists devices to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | A service that provides file sharing over SMB/CIFS protocol, compatible with Windows. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **drift** | The difference between declared intent (defined) and actual observed state (detected) on a node. |
| **chroot** | Change Root — temporarily changing the apparent root directory for a process, used here to modify the base image. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files rather than manual setup. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:48 AM EST.*
