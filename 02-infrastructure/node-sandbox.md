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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD persistently |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Immutable Root

Because the root filesystem resets on reboot, persistent system changes must be written into the **base image** using `overlayroot-chroot`. This command enters the underlying read-only rootfs so edits survive across reboots. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

The same technique is used in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the USB SSD mount.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | Native (overlay-enabled) |
| Docker | — | Native (overlay-enabled) |

The Nginx container runs `nginx:alpine`, maps host port 8088 to container port 80, and uses `restart_policy: unless-stopped`. The EE Kanban web service is a lightweight Python HTTP server (`python3 -m http.server 8088`) serving static files from `/srv/ee-workspace/web`.

### Samba Share

A Samba share named `ee-workspace` is configured for authenticated access:

- **Path:** `/srv/ee-workspace`
- **User:** `maynard` (forced)
- **Access:** writable, no guest, masks `0664`/`0775`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **Services** start: Docker, smbd, ee-kanban-web.

### Key Playbook Workflows

**Initial provisioning order:**

1. `fix_sandbox_usb_quirk.yml` — patches `cmdline.txt`, reboots.
2. `sandbox-immutable.yml` — installs overlayroot, rebuilds initramfs, reboots.
3. `setup_sandbox_ssd.yml` — formats SSD, mounts it, persists fstab via `overlayroot-chroot`.
4. `enable_sandbox_services.yml` — enables Docker & Samba in base image.
5. `sandbox_nginx.yml` / `deploy_ee_kanban_sandbox.yml` — deploys workloads.

**Updating the base OS:**

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, patch, then:
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m
```

### systemd Unit: ee-kanban-web

```ini
[Unit]
Description=EE Kanban Static Web Server
After=network.target

[Service]
User=maynard
WorkingDirectory=/srv/ee-workspace/web
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and no future roles are planned. The node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to prepare the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the system file listing filesystems to mount at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **SMB/smbd** | Server Message Block protocol / Samba daemon — enables file sharing between Linux and other OSes over the network. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **DRF / Drift** | The difference between *defined* (desired) state and *detected* (actual) state in infrastructure management. |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:57 AM EST.*
