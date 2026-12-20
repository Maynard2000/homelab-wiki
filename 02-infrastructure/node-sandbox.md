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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Working Inside the Immutable Root

Because the root filesystem is read-only, standard `systemctl enable` calls won't persist. The `enable_sandbox_services.yml` playbook works around this by using `overlayroot-chroot` to write into the base image layer:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This ensures services survive reboots even though the overlay itself is wiped. The same pattern is used in `setup_sandbox_ssd.yml` to persist the `/etc/fstab` entry for the SSD mount.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | 445 | Native service |
| Docker | — | Native service |

The Nginx container runs `nginx:alpine` with port mapping `8088:80` and a restart policy of `unless-stopped`. The EE Kanban web service uses Python's built-in `http.server` module on port 8088, serving static HTML from `/srv/ee-workspace/web`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** User `maynard` only (no guest access)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads overlayroot hook → mounts tmpfs overlay on read-only base
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`
4. **Services** start: Docker, Samba, `ee-kanban-web`

### Ansible Execution Order

For initial provisioning, playbooks must run in sequence:

1. `fix_sandbox_usb_quirk.yml` — kernel quirk + reboot
2. `sandbox-immutable.yml` — overlayroot + initramfs rebuild
3. `setup_sandbox_ssd.yml` — format, mount, persist fstab
4. `enable_sandbox_services.yml` — enable Docker/Samba in base image
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — app deployment

### Key systemd Unit: `ee-kanban-web.service`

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

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected reality. No services are formally registered in the node YAML (`services.defined: []`), as containerized and ephemeral workloads are managed outside the service registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal environment loaded by the kernel at boot to prepare the real root filesystem |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying code |
| **SSD** | Solid-State Drive — persistent flash-based storage |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection |
| **fstab** | `/etc/fstab` — the system file that defines how disk partitions are mounted at boot |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **Samba (smbd)** | A service that provides file sharing over the SMB/CIFS protocol, compatible with Windows |
| **Nginx** | A high-performance web server and reverse proxy, often run in lightweight containers |
| **Docker** | A platform for running applications in isolated containers |
| **Ansible** | An automation tool that configures servers using YAML-based playbooks |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) |
| **USB quirk** | A kernel flag that forces specific behavior for a USB device that doesn't enumerate correctly by default |
| **`overlayroot-chroot`** | A command that lets you modify the persistent base image underneath the ephemeral overlay |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:43 AM EST.*
