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
| `fix_sandbox_usb_quirk.yml` | Apply USB storage quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag, creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only rootfs using `overlayroot-chroot` — a chroot into the overlay's writable layer so changes survive reboots.

**`fix_sandbox_usb_quirk.yml`** prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then reboots to apply the kernel parameter.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. It also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Method |
|---|---|---|
| Nginx (Docker) | `8088` → `80` | `nginx:alpine` container |
| EE Kanban web | `8088` | `python3 -m http.server` |
| Samba (`smbd`) | standard | authenticated share |
| Docker | — | `docker.io` package |

The Nginx container (`sandbox_nginx.yml`) runs with `restart_policy: unless-stopped` and maps host port `8088` to container port `80`. The playbook includes a verification loop that polls `http://<host>:8088` until it returns HTTP 200.

The EE Kanban deployment (`deploy_ee_kanban_sandbox.yml`) configures an authenticated Samba share at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit `ee-kanban-web.service` that serves static HTML from `/srv/ee-workspace/web` on port `8088` via Python's built-in HTTP server.

### Node Status

Per `profile_infra.yaml`, the sandbox is **registered**, **active**, and shows **no drift** — defined state matches detected state exactly. No services are formally registered in the node YAML's `services` block; they are managed entirely through playbooks.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** reads `/etc/fstab` (persisted via `overlayroot-chroot`), mounting `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services: `docker`, `smbd`, and any custom units like `ee-kanban-web`.

### Ansible Execution Patterns

- **`overlayroot-chroot`** is the critical pattern for surviving reboots. Any `systemctl enable` or fstab edit must run inside this chroot to write to the persistent base layer rather than the ephemeral overlay.
- **Idempotent kernel params**: the USB quirk playbook uses a negative lookahead regex to avoid duplicating the quirk string on repeated runs.
- **Container verification**: the Nginx playbook delegates a URI check back to `localhost` with retries (10 attempts, 2s delay) to confirm the container is serving before declaring success.

### Operational Notes

- To **update the base OS**: run `sandbox-immutable.yml` with `-e overlay_mode=disabled`, reboot, apply patches, then re-run with the default `tmpfs:size=1536m` mode.
- The 1536 MB tmpfs overlay size is a fixed constraint — workloads that write heavily to the root filesystem (not `/mnt/ssd`) will exhaust it.
- Both Nginx and EE Kanban web bind to port `8088`; they cannot run simultaneously without a port conflict.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay (here, tmpfs) on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth Extended filesystem, the standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, often used for USB devices that don't support them reliably. |
| **USB quirk** | A kernel parameter that forces specific USB devices to use a particular driver or behavior, bypassing automatic detection issues. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **Samba (smbd)** | A free implementation of SMB/CIFS networking protocols, allowing Linux machines to share files with Windows and other systems. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:19 PM EST.*
