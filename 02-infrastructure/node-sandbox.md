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

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot. The config file includes a comment documenting the disable-patch-re-enable workflow.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` flag. Creates `/mnt/ssd`, mounts it immediately, then persists the fstab entry inside the read-only base image using `overlayroot-chroot` — a chroot into the underlying read-only root so changes survive reboots.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex that avoids duplication, then triggers a reboot with a 120-second timeout.

**Service Enablement** (`enable_sandbox_services.yml`): Uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent base image, then starts both services in the live overlay. Also launches an `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Method |
|---|---|---|
| Nginx (Docker) | 8088 | `nginx:alpine` container |
| EE Kanban Web | 8088 | Python `http.server` |
| Samba (`smbd`) | 445 | Authenticated share |
| Docker | — | Container runtime |

The Nginx container (`sandbox_nginx.yml`) maps host port 8088 to container port 80 with `restart_policy: unless-stopped`. The playbook includes a verification step that polls `http://{{ ansible_host }}:8088` until it returns HTTP 200 (up to 10 retries, 2-second delay).

The EE Kanban deployment (`deploy_ee_kanban_sandbox.yml`) configures an authenticated Samba share at `/srv/ee-workspace` restricted to user `maynard`, and creates a systemd unit (`ee-kanban-web.service`) running `python3 -m http.server 8088` from the workspace's `web/` subdirectory.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay on the read-only SD card root.
2. **Kernel** reads `/boot/firmware/cmdline.txt` including the USB quirk parameter.
3. **systemd** mounts `/mnt/ssd` from `/etc/fstab` (persisted via `overlayroot-chroot`).
4. **Services** start: Docker, Samba, and any enabled units.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent changes must be written into the base image using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable myservice'
```

This chroots into the read-only SD card layer, allowing fstab edits, service enablement, and package installs that survive reboots.

### Ansible Execution Order

The recommended playbook sequence for initial setup:

1. `fix_sandbox_usb_quirk.yml` — ensure USB SSD is reliably detected
2. `setup_sandbox_ssd.yml` — format and mount persistent storage
3. `sandbox-immutable.yml` — enable the overlay filesystem
4. `enable_sandbox_services.yml` — enable Docker/Samba in base image
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy workloads

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all three defined roles are detected as active. No services are formally defined in the node profile (`services.defined: []`), as containerized and ephemeral services are managed at the playbook level rather than tracked as persistent node services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — all data is lost on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay (tmpfs) on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and scripts needed to mount the real root filesystem. |
| **ext4** | Fourth extended filesystem, a standard Linux journaling filesystem. |
| **nodiscard** | An ext4 mount/format option that disables TRIM/discard operations, useful over USB where TRIM may be unreliable. |
| **USB quirk** | A kernel parameter that forces specific USB devices to use a particular driver or behavior, fixing enumeration or compatibility issues. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot, their mount points, and options. |
| **overlayroot-chroot** | A command that opens a shell inside the underlying read-only base image, allowing persistent modifications despite the overlay. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and deploying software. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment.

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:11 AM EST.*
