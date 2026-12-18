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
| `setup_sandbox_ssd.yml` | Format USB SSD, persist fstab |
| `fix_sandbox_usb_quirk.yml` | Apply USB quirk, reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 → 80 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web.service`) |
| Samba (`smbd`) | 445 | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated for user `maynard` only (guest access disabled). The Kanban web server runs a Python `http.server` on port 8088 from `/srv/ee-workspace/web`.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes (fstab entries, systemd enables) must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This command enters the read-only base layer and modifies it directly, so the change survives reboots.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the overlayroot hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via fstab entry (persisted in base image).
4. **Services** start: Docker, Samba, `ee-kanban-web`.

### systemd Unit: ee-kanban-web

Deployed by `deploy_ee_kanban_sandbox.yml`:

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

### Typical Deployment Flow

```bash
# 1. Fix USB quirk (one-time, triggers reboot)
ansible-playbook fix_sandbox_usb_quirk.yml

# 2. Format & mount SSD
ansible-playbook setup_sandbox_ssd.yml

# 3. Enable services in base image
ansible-playbook enable_sandbox_services.yml

# 4. Deploy Kanban + Samba
ansible-playbook deploy_ee_kanban_sandbox.yml

# 5. (Optional) Deploy Nginx container
ansible-playbook sandbox_nginx.yml
```

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active` across defined, detected, and future states. No services are formally registered in the node profile's service list; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel flag that forces a specific driver behavior for a USB device, often to fix enumeration or compatibility issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol (the protocol Windows uses for file sharing). `smbd` is the daemon. |
| **Docker** | A platform for running applications in isolated containers. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means the system matches its configuration exactly. |
| **Ansible playbook** | A YAML file containing a list of automation tasks to configure or deploy something on target hosts. |
| **overlayroot-chroot** | A command that lets you enter the underlying read-only base filesystem of an overlayroot system to make persistent changes. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:34 AM EST.*
