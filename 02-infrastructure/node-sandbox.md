# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and [CI/CD](#learning-corner) environment. Its defining architectural feature is an **immutable root filesystem**: all changes are discarded on reboot, making it ideal for testing, experimentation, and disposable workloads.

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

The node carries three defined roles:

- `staging-worker`
- `ci-sandbox`
- `immutable-debian-sandbox`

### Current Status

The node YAML shows `registered: false` and `detected: unreachable`, with **drift present**. The defined roles have not been confirmed by discovery, and no services are currently detected as running. This indicates the node is either offline or has not yet completed its first discovery cycle.

---

## Configuration & Components

### Playbook Inventory

The sandbox is managed by a suite of [Ansible](/glossary#ansible) playbooks, each addressing a specific layer of the stack:

| Playbook | Purpose |
|---|---|
| `sandbox-immutable.yml` | Install & configure overlayroot |
| `setup_sandbox_ssd.yml` | Format, mount, persist USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk & reboot |
| `enable_sandbox_services.yml` | Enable Docker & Samba in overlay |
| `sandbox_nginx.yml` | Deploy Nginx container on port 8088 |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web server |

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): The playbook installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs via `update-initramfs -u` so the overlay hook fires at boot. The config file is annotated with instructions for base-OS patching.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and the `nodiscard` extension flag. The mount is applied immediately and then persisted into `/etc/fstab` inside the overlay using `overlayroot-chroot`, ensuring the entry survives into the base image when updates are applied.

**USB Quirk** (`fix_sandbox_usb_quirk.yml`): Prepends `usb-storage.quirks=174c:55aa:u` to `/boot/firmware/cmdline.txt` using a regex guard that prevents duplication, then triggers a reboot with a 120-second timeout.

**Service Persistence** (`enable_sandbox_services.yml`): Because the root is read-only, `systemctl enable` alone won't persist. This playbook uses `overlayroot-chroot` to enable `docker.service` and `smbd.service` inside the base image, then starts them in the live overlay. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**Nginx Container** (`sandbox_nginx.yml`): Deploys an `nginx:alpine` container named `nginx_sandbox`, mapping host port **8088** to container port 80. The playbook adds user `maynard` to the `docker` group, starts Docker, and verifies the container responds with HTTP 200 via a retry loop (10 attempts, 2-second delay).

**Kanban & Samba** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share `[ee-workspace]` at `/srv/ee-workspace` (user `maynard`, no guest access, masks `0664`/`0775`). A systemd unit `ee-kanban-web.service` runs a Python 3 HTTP server on port **8088** serving static files from `/srv/ee-workspace/web`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx_sandbox`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (Python HTTP) |
| Samba (`smbd`) | 445 | systemd |
| Docker | — | systemd |

> **Note:** Both Nginx and EE Kanban web target port 8088. Only one can bind at a time; the active service depends on which playbook was run last.

---

## Deployment & Wiring

### Execution Order

The playbooks are designed to run in sequence during initial provisioning:

1. **`fix_sandbox_usb_quirk.yml`** — Apply USB quirk and reboot so the SSD enumerates reliably.
2. **`setup_sandbox_ssd.yml`** — Format and mount the SSD, persist fstab in the base image.
3. **`sandbox-immutable.yml`** — Install overlayroot, configure tmpfs overlay, rebuild initramfs.
4. **`enable_sandbox_services.yml`** — Enable Docker and Samba inside the overlay base, start services, launch Kanban Compose stack.
5. **`sandbox_nginx.yml`** — Deploy Nginx container (alternative to Kanban web on same port).
6. **`deploy_ee_kanban_sandbox.yml`** — Configure Samba share and Kanban systemd web service.

### Systemd Units

| Unit | File | Trigger |
|---|---|---|
| `ee-kanban-web.service` | `/etc/systemd/system/` | `deploy_ee_kanban_sandbox.yml` |

The Kanban web unit runs as user `maynard`, executes `python3 -m http.server 8088` from the workspace web directory, and is configured with `Restart=always` for resilience.

### Base OS Update Procedure

Because the root is immutable, updating the base OS requires a deliberate workflow:

```bash
# 1. Disable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled

# 2. Reboot — root is now writable
ssh sandbox 'reboot'

# 3. Apply patches, updates, config changes
ssh sandbox 'sudo apt update && sudo apt upgrade -y'

# 4. Re-enable overlay
ansible-playbook sandbox-immutable.yml -e overlay_mode=tmpfs:size=1536m

# 5. Reboot — changes are now baked into the base image
ssh sandbox 'reboot'
```

### Drift & Registration

The node currently shows `registered: false` with `detected: unreachable`. Once the node comes online, a discovery run should populate the `detected` roles and services arrays, clearing the drift flag. Until then, the defined roles (`staging-worker`, `ci-sandbox`, `immutable-debian-sandbox`) remain operator intent only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **CI

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:35 AM EST.*
