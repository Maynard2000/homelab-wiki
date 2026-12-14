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
| `fix_sandbox_usb_quirk.yml` | Apply kernel USB quirk for ASMedia |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 → 80 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlay |

The Nginx container runs `nginx:alpine` with restart policy `unless-stopped`. The EE Kanban web service serves static HTML from `/srv/ee-workspace/web` via Python's built-in HTTP server on port 8088.

### Samba Share

The `ee-workspace` share is configured in `/etc/samba/smb.conf` with authenticated access only (`guest ok = no`), restricted to user `maynard` with `force user = maynard`. File masks are set to `0664` / `0775` for group-writable collaboration.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent configuration changes must be written into the **base image** using `overlayroot-chroot`. This command enters the read-only base layer so that `systemctl enable`, fstab entries, and package installs survive across reboots. The `enable_sandbox_services.yml` playbook demonstrates this pattern:

```yaml
overlayroot-chroot /bin/bash -c '
  systemctl enable docker.service smbd.service
'
```

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` from `LABEL=ee-ssd` (fstab entry persisted in base image).
4. **Services** start: Docker, Samba, and any enabled units.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable Docker/Samba in base image, start containers |
| 5 | `sandbox_nginx.yml` | Pull & run Nginx container, verify HTTP 200 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web service |

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected state, and the node is `active`. No services are formally registered in the node YAML (`services.defined: []`), meaning container and systemd services are managed outside the profile's service tracking.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents vanish on reboot |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to mount the real root |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem |
| **TRIM** | A command that tells SSDs which blocks are no longer in use; disabled here (`nodiscard`) because USB enclosures often don't support it reliably |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device to work around enumeration or protocol issues |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot |
| **systemd** | The init system and service manager used by Debian and most modern Linux distributions |
| **Samba / smbd** | Software that implements SMB/CIFS file sharing on Linux, allowing Windows and other clients to access files |
| **Docker** | A platform for running applications in isolated containers |
| **Nginx** | A high-performance web server and reverse proxy |
| **drift** | The difference between defined (intended) state and detected (actual) state in the homelab's infrastructure profile |
| **overlayroot-chroot** | A command that enters the persistent base image layer (beneath the overlay) so changes survive reboots |
| **Ansible playbook** | A YAML file defining automated configuration tasks executed against target hosts |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:20 PM EST.*
