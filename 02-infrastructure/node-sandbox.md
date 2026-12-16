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
| `setup_sandbox_ssd.yml` | Format & persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file includes a comment documenting the patch workflow.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only rootfs using `overlayroot-chroot`.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` and reboots to apply the kernel parameter.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image, then starts both services. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**`sandbox_nginx.yml`** ensures Docker is installed, adds user `maynard` to the `docker` group, and runs an `nginx:alpine` container mapped to host port **8088**. A verification task polls `http://<host>:8088` until it returns HTTP 200.

**`deploy_ee_kanban_sandbox.yml`** configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that serves static HTML via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| ee-kanban-web | 8088 | systemd |
| Samba (smbd) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and ee-kanban-web target port 8088. Only one should be active at a time; the Nginx container and the Kanban web service are alternative deployments for the same role.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — overlayroot hook mounts tmpfs overlay on read-only SD card base.
2. **Kernel** — USB quirk parameter forces ASMedia device to use `u` (unusual) storage protocol.
3. **systemd** — Docker and Samba start (enabled via `overlayroot-chroot` in base image).
4. **Mount** — `/mnt/ssd` mounts from `/etc/fstab` (persisted in base image).
5. **Containers/Services** — Docker Compose stacks or systemd units serve workloads.

### Systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, serves from `/srv/ee-workspace/web`, uses `Restart=always`, and is enabled via `WantedBy=multi-user.target`. The playbook triggers a `daemon_reload` and restart on change.

### Operational Notes

- **Patching the base OS:** Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`, reboot, apply updates, then re-run with default `tmpfs:size=1536m` and reboot again.
- **Persisting services:** Any `systemctl enable` must be done inside `overlayroot-chroot` to write to the base image's systemd symlinks; otherwise the enable is lost on reboot.
- **SSD dependency:** If the USB SSD is absent, the `nofail` mount option prevents boot hang, but Docker Compose stacks and Samba shares on `/mnt/ssd` will be unavailable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, resetting changes at boot. |
| **initramfs** | Initial RAM filesystem — a minimal root loaded by the kernel early in boot to mount the real root. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format flag disabling TRIM/discard operations (useful over USB). |
| **USB quirk** | A kernel parameter overriding default USB storage behavior for a specific device ID. |
| **Samba (smbd)** | A service providing file sharing over the SMB/CIFS protocol (Windows-compatible network shares). |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Ansible playbook** | A YAML file defining automation tasks executed against target hosts. |
| **overlayroot-chroot** | A command that enters the persistent base image's filesystem namespace, allowing writes to survive reboots. |
| **drift** | The difference between defined (desired) state and detected (actual) state in the homelab inventory. |
| **nofail** | A mount option that allows boot to continue even if the device is missing. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:05 AM EST.*
