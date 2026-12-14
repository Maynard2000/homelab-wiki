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
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | systemd, share `ee-workspace` |
| Docker | — | systemd, enabled via overlayroot-chroot |

> **Note:** Both Nginx and EE Kanban web bind to port **8088** — only one can run at a time.

### Samba Share

The `deploy_ee_kanban_sandbox.yml` playbook configures an authenticated Samba share at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard` and group-writable masks (`0664`/`0775`).

### Docker & Overlayroot Interaction

Because the root filesystem is read-only, systemd services must be enabled **inside the persistent base image** using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

This writes the symlinks into the read-only base layer so they survive reboots. The `enable_sandbox_services.yml` playbook then starts them in the live overlay.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads `overlayroot` hook → mounts tmpfs overlay on root.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** reads `/etc/fstab` → mounts `LABEL=ee-ssd` at `/mnt/ssd`.
4. **systemd** starts enabled services (Docker, smbd, ee-kanban-web).

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format SSD, mount, persist fstab via chroot |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start in overlay |
| 5 | `deploy_ee_kanban_sandbox.yml` | Configure Samba, deploy Kanban web service |

### Updating the Base OS

Since the root is immutable, OS updates require a three-step process:

1. Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`
2. Reboot, apply patches, reboot again
3. Re-run `sandbox-immutable.yml` with default `overlay_mode` to re-enable the overlay

### Drift Status

The node reports **zero drift** — all defined roles match detected state, and the node is fully active. No services are formally defined in the node YAML (services are managed at the playbook level rather than declared in `profile_infra.yaml`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian package that layers a writable overlay on top of a read-only root filesystem, making the base OS immutable. |
| **initramfs** | Initial RAM filesystem — a small filesystem loaded into memory at boot that contains drivers and hooks needed before the real root filesystem is mounted. |
| **ext4** | Fourth Extended filesystem — the standard Linux filesystem for hard drives and SSDs. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled over USB (`nodiscard`) because many USB bridges don't support it reliably. |
| **USB quirk** | A kernel flag that forces special handling for a specific USB device (identified by vendor:product ID) to work around enumeration or protocol bugs. |
| **fstab** | `/etc/fstab` — the file that tells Linux which filesystems to mount at boot, where, and with what options. |
| **Samba / smbd** | Software that lets Linux share files over SMB/CIFS protocol, the same protocol Windows uses for network file sharing. `smbd` is the daemon process. |
| **systemd** | The init system and service manager on modern Linux — responsible for starting, stopping, and supervising background services. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state). Zero drift means the system matches its declared intent. |
| **Ansible playbook** | A YAML file containing a list of automation tasks. Playbooks are idempotent — running them multiple times produces the same result without side effects. |
| **`overlayroot-chroot`** | A command that lets you run shell commands inside the *base* (read-only) filesystem layer, so changes persist across reboots even when the live overlay is active. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:51 PM EST.*
