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
| `setup_sandbox_ssd.yml` | Format & mount USB SSD |
| `fix_sandbox_usb_quirk.yml` | Apply USB kernel quirk |
| `enable_sandbox_services.yml` | Enable Docker & Samba |
| `sandbox_nginx.yml` | Deploy Nginx container |
| `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |

### Key Playbook Details

**`sandbox-immutable.yml`** installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, and rebuilds the initramfs (`update-initramfs -u`) so the overlay hook activates at boot.

**`setup_sandbox_ssd.yml`** formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it to `/mnt/ssd`, then persists the fstab entry inside the read-only rootfs using `overlayroot-chroot`.

**`fix_sandbox_usb_quirk.yml`** injects `usb-storage.quirks=174c:55aa:u` into `/boot/firmware/cmdline.txt` and reboots to apply the kernel parameter.

**`enable_sandbox_services.yml`** uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 → 80 | Docker container |
| EE Kanban web | 8088 | systemd (`ee-kanban-web.service`) |
| Samba (`smbd`) | 445 | systemd, share `ee-workspace` |
| Docker | — | systemd |

The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, authenticated as user `maynard` with `force user = maynard`, create mask `0664`, and directory mask `0775`.

The `ee-kanban-web.service` runs a Python 3 HTTP server on port **8088** from `/srv/ee-workspace/web`, set to `Restart=always` under user `maynard`.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** — overlayroot hook mounts tmpfs overlay on read-only SD card base.
2. **Kernel** — `usb-storage.quirks=174c:55aa:u` ensures ASMedia SSD enumerates reliably.
3. **fstab** — `LABEL=ee-ssd` mounts at `/mnt/ssd` with `noatime,nofail`.
4. **systemd** — Docker, smbd, and `ee-kanban-web` start automatically.

### Applying Changes

Because the root is ephemeral, persistent configuration changes must be written inside the overlay's persistent layer using `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable <service>'
```

To update the base OS image itself:

```bash
ansible-playbook sandbox-immutable.yml -e overlay_mode=disabled
# reboot, patch, then re-enable:
ansible-playbook sandbox-immutable.yml
```

### Drift Status

The node YAML confirms **zero drift** — all three roles are both defined and detected. No services are formally defined in the node profile (services are managed at the playbook level), and no models are loaded.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (lost on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines for building, testing, and deploying code. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the file that defines how disk partitions are mounted at boot. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba / smbd** | Software providing file-sharing services compatible with Windows SMB/CIFS protocol. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications via a YAML file. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node. |
| **`overlayroot-chroot`** | A command that enters the persistent overlay's chroot environment, allowing writes to survive reboots. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:45 AM EST.*
