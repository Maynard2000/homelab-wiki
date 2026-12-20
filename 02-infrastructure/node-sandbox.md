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

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; they are mutually exclusive deployments.

### Samba Share: `ee-workspace`

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. The share is browsable, writable, and uses `create mask = 0664` / `directory mask = 0775`.

### EE Kanban Web Service

A lightweight static web server runs via `python3 -m http.server 8088` from `/srv/ee-workspace/web`, managed as a systemd unit (`ee-kanban-web.service`) with `Restart=always` and `WantedBy=multi-user.target`.

---

## Deployment & Wiring

### Bootstrapping Order

The playbooks must be applied in sequence to build the node correctly:

1. **`fix_sandbox_usb_quirk.yml`** — Injects `usb-storage.quirks=174c:55aa:u` into `/boot/firmware/cmdline.txt` and reboots. This ensures the ASMedia SSD enumerates reliably on subsequent boots.

2. **`setup_sandbox_ssd.yml`** — Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, then persists the fstab entry inside the overlay using `overlayroot-chroot`. This is critical: without the chroot step, the fstab entry would be lost on reboot.

3. **`sandbox-immutable.yml`** — Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot.

4. **`enable_sandbox_services.yml`** — Enables `docker.service` and `smbd.service` inside the persistent overlay layer via `overlayroot-chroot`, then starts them immediately. Also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

5. **`sandbox_nginx.yml`** — Installs `docker.io`, adds user `maynard` to the `docker` group, pulls `nginx:alpine`, and runs it with port mapping `8088:80`. Includes a verification step that polls `http://{{ ansible_host }}:8088` until HTTP 200 (10 retries, 2s delay).

6. **`deploy_ee_kanban_sandbox.yml`** — Configures the Samba share block in `/etc/samba/smb.conf` and deploys the `ee-kanban-web.service` systemd unit. Handlers restart `smbd` and reload/start the web service.

### Key Technical Patterns

**`overlayroot-chroot` for persistence:** Because the root filesystem is read-only, any change that must survive reboots (fstab entries, systemd enables) is written inside the overlay's persistent layer using `overlayroot-chroot /bin/bash -c '...'`. This is the standard pattern for all sandbox configuration that needs to stick.

**Idempotent USB quirk injection:** The `fix_sandbox_usb_quirk.yml` playbook uses a negative lookahead regex (`^(?!.*usb-storage\.quirks=174c:55aa:u)(.*)$`) to ensure the quirk string is only prepended if not already present, making the playbook safely re-runnable.

**Docker Compose from SSD:** The EE Kanban stack lives at `/mnt/ssd/ee-kanban` and is launched via `docker compose up -d`, keeping container definitions on persistent storage rather than the ephemeral root.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for disks and SSDs. |
| **TRIM / nodiscard** | TRIM is a command that tells an SSD which data blocks are no longer in use so it can internally clean them. `nodiscard` disables this, often used over USB where TRIM support is unreliable. |
| **USB quirk** | A kernel-level workaround applied via `usb-storage.quirks=` to fix enumeration or behavior issues with a specific USB device (identified by vendor:product ID). |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot, where, and with what options. |
| **systemd** | The default init system and service manager

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:25 AM EST.*
