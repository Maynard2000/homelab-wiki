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

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying read-only layer so the mount survives across reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots with a 120-second timeout.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. This playbook uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the base image, then starts both services in the live overlay. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Method |
|---|---|---|
| Nginx (Docker) | 8088 | `nginx:alpine` container |
| EE Kanban Web | 8088 | `python3 -m http.server` |
| Samba (`smbd`) | 445 | Native, auth for `maynard` |
| Docker | — | `docker.io` package |

The Nginx container (`sandbox_nginx.yml`) maps host port 8088 to container port 80 with an `unless-stopped` restart policy. The playbook includes a verification loop that polls `http://<host>:8088` up to 10 times with 2-second delays, confirming HTTP 200 before reporting success.

The EE Kanban deployment (`deploy_ee_kanban_sandbox.yml`) configures an authenticated Samba share at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit (`ee-kanban-web.service`) that serves static HTML from `/srv/ee-workspace/web` on port 8088 via Python's built-in HTTP server.

---

## Deployment & Wiring

### Deployment Order

The playbooks have a strict dependency chain:

1. **`fix_sandbox_usb_quirk.yml`** — Must run first; the SSD won't enumerate reliably without the kernel quirk. Reboots the node.
2. **`setup_sandbox_ssd.yml`** — Formats and mounts the SSD. Persists fstab via `overlayroot-chroot`.
3. **`sandbox-immutable.yml`** — Installs overlayroot and rebuilds initramfs. Reboot to activate.
4. **`enable_sandbox_services.yml`** — Enables Docker and Samba in the base image, starts them live, launches Kanban Compose stack.
5. **`sandbox_nginx.yml`** / **`deploy_ee_kanban_sandbox.yml`** — Deploy web services.

### Systemd Units

Two custom systemd units are deployed to the sandbox:

- **`ee-kanban-web.service`** — Runs as user `maynard`, executes `python3 -m http.server 8088` from the workspace web directory, with `Restart=always` and `WantedBy=multi-user.target`.
- **Samba (`smbd`)** — Standard Debian package service, enabled via `overlayroot-chroot` for persistence.

### Network & Access

The sandbox is accessible via SSH on its registered port. Samba shares are restricted to authenticated user `maynard` with `force user = maynard`, `create mask = 0664`, and `directory mask = 0775`. The user `maynard` is added to the `docker` group for container management without root.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift**: all three defined roles are detected, status is `active` across defined/detected/future states, and no services are listed as defined-but-undetected. The node is fully converged.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **tmpfs** | Temporary File System — a filesystem that lives in RAM. Fast but volatile; contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay (here, tmpfs) on top of a read-only root filesystem, discarding all changes at reboot. |
| **initramfs** | Initial RAM Filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root filesystem. Overlayroot hooks in here. |
| **ext4** | Fourth Extended Filesystem — a standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, which is safer over USB where TRIM support can be unreliable. |
| **USB quirk** | A kernel parameter that forces

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:57 PM EST.*
