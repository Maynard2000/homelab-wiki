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

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The overlay mode is a variable — pass `-e overlay_mode=disabled` to temporarily disable it for base-OS patching.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry *inside the overlayroot chroot* so it survives reboots.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots the node to apply the kernel-level quirk.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image, then starts both services. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Mechanism |
|---|---|---|
| Nginx (Docker) | `8088` | `nginx:alpine` container |
| EE Kanban Web | `8088` | Python `http.server` systemd unit |
| Samba (`smbd`) | 445 | Authenticated share for `maynard` |
| Docker | — | Container runtime |

> **Note:** Both Nginx and EE Kanban web target port `8088`. Only one should run at a time; the `sandbox_nginx.yml` playbook deploys Nginx as a Docker container, while `deploy_ee_kanban_sandbox.yml` creates a systemd unit (`ee-kanban-web.service`) running `python3 -m http.server 8088` from `/srv/ee-workspace/web`.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share:

- **Share name:** `ee-workspace`
- **Path:** `/srv/ee-workspace`
- **Access:** user `maynard` only (no guest access)
- **Permissions:** `create mask = 0664`, `directory mask = 0775`

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook → mounts read-only base + tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt` → USB SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and `ee-kanban-web` (if enabled).

### Managing the Immutable Root

To patch the base OS:

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot — root is now writable
# 3. Apply OS updates / config changes
# 4. Re-enable overlay
ansible-playbook sandbox-immutable.yml
# 5. Reboot — changes are now baked into the base image
```

### Full Provisioning Order

Run playbooks in this sequence for a fresh sandbox:

1. `fix_sandbox_usb_quirk.yml` — USB quirk + reboot
2. `sandbox-immutable.yml` — overlayroot setup
3. `setup_sandbox_ssd.yml` — SSD format, mount, fstab
4. `enable_sandbox_services.yml` — Docker, Samba, Kanban stack
5. `sandbox_nginx.yml` *or* `deploy_ee_kanban_sandbox.yml` — web serving

### Drift Status

Per `profile_infra.yaml`, the sandbox node reports **zero drift**: all three defined roles match detected roles, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains the tools needed to mount the real root filesystem. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **SSD** | Solid-State Drive — persistent flash-based storage with no moving parts. |
| **ext4** | Fourth Extended Filesystem — a standard, stable Linux filesystem format. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled here (`nodiscard`) because USB enclosures may not support it reliably. |
| **USB quirk** | A kernel-level workaround applied to a specific USB device (identified by vendor:product ID) to fix enumeration or compatibility issues. |
| **cmdline.txt** | The Raspberry Pi's kernel

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:56 AM EST.*
