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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, auth share |
| Docker | — | systemd, container runtime |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; the other must be stopped or remapped.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and `create mask = 0664`.

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys an `nginx:alpine` container with `restart_policy: unless-stopped`.

---

## Deployment & Wiring

### Boot-Time Sequence

1. **Initramfs** loads the overlayroot hook — root becomes tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` via `fstab` entry (persisted inside overlay via `overlayroot-chroot`).
4. **systemd** starts Docker, Samba, and any enabled services.

### Persisting Changes on an Immutable Root

Because the root resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This pattern is used in both `enable_sandbox_services.yml` and `setup_sandbox_ssd.yml` to write fstab entries and enable services inside the read-only base.

### Key Playbook Details

**`sandbox-immutable.yml`** — Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and runs `update-initramfs -u` to activate the hook.

**`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, then persists the fstab entry inside the overlay base image.

**`fix_sandbox_usb_quirk.yml`** — Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard against duplication, then reboots with a 120-second timeout.

**`sandbox_nginx.yml`** — Installs `docker.io`, adds user `maynard` to the `docker` group, runs `nginx:alpine` on host port 8088 → container port 80, then polls `http://<host>:8088` until HTTP 200 (10 retries, 2s delay).

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift** — all defined roles match detected roles, and status is `active` across defined, detected, and future states. No services are formally defined in the node YAML; they are managed entirely through playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem (including overlayroot hooks). |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, useful over USB where TRIM is unreliable. |
| **USB quirk** | A kernel parameter that forces specific USB device behavior (here, `u` = ignore UAS driver, use standard USB mass storage). |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | A service that implements SMB/CIFS protocol, allowing Linux to share files with Windows and other network clients. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a single YAML file. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means the system matches its specification. |
| **Ansible playbook** | A YAML file containing ordered tasks that Ansible executes on target hosts to configure or deploy software. |
| **overlayroot-chroot** | A command that enters the *base* (read-only

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:21 AM EST.*
