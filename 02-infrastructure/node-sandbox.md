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
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; they are mutually exclusive deployments.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Docker Workloads

The `enable_sandbox_services.yml` playbook starts Docker and launches an `ee-kanban` compose stack from `/mnt/ssd/ee-kanban`. The `sandbox_nginx.yml` playbook deploys a standalone `nginx:alpine` container with `restart_policy: unless-stopped`.

---

## Deployment & Wiring

### Boot-Time Overlay Workflow

1. **`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and runs `update-initramfs -u` to activate the hook.
2. **`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots (120 s timeout) so the kernel recognises the ASMedia bridge reliably.
3. **`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 (`-L ee-ssd -E nodiscard`), mounts it at `/mnt/ssd`, then uses `overlayroot-chroot` to write the fstab entry into the *base* image so the mount survives reboots.

### Persisting Services Across Reboots

Because the root resets on every boot, enabling services requires writing into the base image via `overlayroot-chroot`:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

This pattern is used in `enable_sandbox_services.yml` to ensure Docker and Samba are enabled in the underlying rootfs, not just the ephemeral overlay.

### EE Kanban Web Service

The `ee-kanban-web.service` unit runs a Python 3 HTTP server on port 8088 from `/srv/ee-workspace/web` under user `maynard` with `Restart=always`. It is deployed via `ansible.builtin.copy` into `/etc/systemd/system/` and enabled with `daemon_reload: true`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all three defined roles are detected, status is `active`, and no services are defined in the profile (services are managed entirely through playbooks rather than the infra profile).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory during early boot to prepare the real root filesystem. |
| **ext4** | Fourth Extended filesystem — the standard Linux journaling filesystem. |
| **TRIM / nodiscard** | TRIM is a command that tells SSDs which blocks are no longer in use. `nodiscard` disables it, useful over USB where TRIM may not be supported. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (by vendor:product ID) to work around enumeration or protocol issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot and where. |
| **Samba / smbd** | Samba is a software suite providing file and print sharing compatible with Windows SMB/CIFS protocols. `smbd` is the daemon that serves file shares. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications from a YAML file. |
| **systemd** | The default init system and service manager on modern Linux distributions; manages services, mounts, and boot targets. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift means reality matches intent. |
| **Ansible playbook** | A YAML file containing a list of automation tasks and their configuration, executed against target hosts. |
| **`overlayroot-chroot`** | A helper command that lets you run commands inside the *base* (read-only) rootfs rather than the active overlay, used to persist changes across reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:14 PM EST.*
