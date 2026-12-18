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

### Services & Ports

The sandbox exposes services on port **8088** via two mechanisms:

- **Nginx (Docker):** `nginx:alpine` container mapped `8088→80`, managed by `sandbox_nginx.yml` with `restart_policy: unless-stopped`.
- **EE Kanban (systemd):** `ee-kanban-web.service` runs `python3 -m http.server 8088` from `/srv/ee-workspace/web`, user `maynard`, `Restart=always`.

Docker and Samba (`smbd`) are enabled inside the persistent base image via `overlayroot-chroot`, ensuring they survive reboots. The Samba share `[ee-workspace]` maps to `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`.

### Node Status

| Field | Value |
|---|---|
| Registered | `true` |
| Status (defined) | `active` |
| Status (detected) | `active` |
| Drift | `none` |
| Loaded models | *(none)* |

---

## Deployment & Wiring

### Boot-Time Wiring

1. **Kernel cmdline** (`/boot/firmware/cmdline.txt`): `usb-storage.quirks=174c:55aa:u` prepended to ensure the ASMedia SSD enumerates reliably.
2. **Initramfs**: `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates the tmpfs overlay before `pivot_root`.
3. **fstab** (inside base image via `overlayroot-chroot`): `LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2` persists the SSD mount across reboots.

### Systemd Units

| Unit | Trigger | Detail |
|---|---|---|
| `ee-kanban-web.service` | `deploy_ee_kanban_sandbox.yml` | Python HTTP on `:8088` |
| `docker.service` | `enable_sandbox_services.yml` | Enabled via overlayroot-chroot |
| `smbd.service` | `enable_sandbox_services.yml` | Enabled via overlayroot-chroot |

### Playbook Execution Order

The recommended deployment sequence is:

1. `fix_sandbox_usb_quirk.yml` — apply USB quirk, reboot
2. `sandbox-immutable.yml` — install overlayroot, reboot
3. `setup_sandbox_ssd.yml` — format SSD, persist fstab
4. `enable_sandbox_services.yml` — enable Docker & Samba
5. `sandbox_nginx.yml` or `deploy_ee_kanban_sandbox.yml` — deploy workload

### Key Operational Notes

- **Immutable updates:** Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`, reboot, make changes, then re-run with default `tmpfs:size=1536m`.
- **Docker persistence:** Containers and images must live on `/mnt/ssd` (e.g., `/mnt/ssd/ee-kanban`) since the root resets on reboot.
- **Samba persistence:** The `smb.conf` block is written to the base image via `overlayroot-chroot` so it survives reboots.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **USB** | Universal Serial Bus — the port/protocol used to connect the external SSD. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally erase them. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **tmpfs** | A temporary filesystem stored in RAM. Fast but volatile — contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu package that layers a writable overlay on top of a read-only root filesystem, making the system immutable. |
| **initramfs** | Initial RAM Filesystem — a small filesystem loaded into memory at boot that prepares the real root filesystem before handing control over. |
| **pivot_root** | A Linux syscall that switches the running process's view of the root directory — used by overlayroot to activate the overlay. |
| **fstab** | Filesystem Table (`/etc/fstab`) — a config file listing which storage devices to mount and where, at boot time. |
| **Samba / smbd** | A service that implements the SMB/CIFS protocol, allowing Linux machines to share files with Windows, macOS, and other Linux systems. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight Docker containers. |
| **Docker** | A platform for running applications in isolated containers — lightweight, portable virtual environments. |
| **Ansible** | An automation tool that configures servers by running declarative YAML "playbooks" over SSH. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the node matches its spec. |
| **Kernel quirk** | A workaround flag that tells the Linux kernel to handle a specific hardware device differently, often to fix enumeration or compatibility issues. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:34 PM EST.*
