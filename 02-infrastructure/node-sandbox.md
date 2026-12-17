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

### Key Configuration Details

**Overlayroot** (`sandbox-immutable.yml`): Installs the `overlayroot` package, writes `/etc/overlayroot.conf` with `overlayroot="tmpfs:size=1536m"`, then rebuilds the initramfs (`update-initramfs -u`) so the hook activates at boot.

**SSD Setup** (`setup_sandbox_ssd.yml`): Formats `/dev/sda1` as ext4 with label `ee-ssd` and `nodiscard`, mounts it at `/mnt/ssd`, then uses `overlayroot-chroot` to persist the fstab entry inside the read-only base image.

**Service Enablement** (`enable_sandbox_services.yml`): Because the root is read-only, systemd units cannot be enabled normally. The playbook uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service` inside the persistent layer, then starts both services. It also launches the `ee-kanban` Docker Compose stack from `/mnt/ssd/ee-kanban`.

**Nginx Container** (`sandbox_nginx.yml`): Runs `nginx:alpine` in Docker, mapping host port **8088** to container port 80. Includes a health-check loop that polls until HTTP 200 is returned.

**EE Kanban Deployment** (`deploy_ee_kanban_sandbox.yml`): Configures an authenticated Samba share (`[ee-workspace]` at `/srv/ee-workspace`, user `maynard` only) and creates a systemd unit `ee-kanban-web.service` that serves static HTML via `python3 -m http.server` on port **8088**.

### Services & Ports

| Service | Port | Type |
|---|---|---|
| Nginx (Docker) | 8088 | Container |
| EE Kanban Web | 8088 | systemd |
| Samba (smbd) | 445 | Native |
| Docker | — | Native |

> **Note:** Both Nginx and EE Kanban web bind to port 8088. Only one can be active at a time; the other must be stopped or remapped.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook — root becomes a tmpfs overlay over the SD card base.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`, ensuring the ASMedia SSD enumerates reliably.
3. **systemd** mounts `/mnt/ssd` via the fstab entry persisted by `overlayroot-chroot`.
4. **Docker** and **smbd** start (enabled inside the persistent layer).
5. **ee-kanban-web** or **nginx** serves on port 8088 depending on which is enabled.

### Applying Changes

Since the root resets on every reboot, all persistent changes must go through `overlayroot-chroot`. The standard workflow:

```bash
# Run a playbook that uses overlayroot-chroot internally
ansible-playbook ~/homelab-iac/playbooks/enable_sandbox_services.yml

# To update the base OS image:
ansible-playbook ~/homelab-iac/playbooks/sandbox-immutable.yml -e overlay_mode=disabled
# ... reboot, patch, then re-enable ...
ansible-playbook ~/homelab-iac/playbooks/sandbox-immutable.yml
```

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all three defined roles are detected, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML (`services.defined: []`), meaning service management is handled entirely through playbooks rather than declarative inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **TRIM** | A command that tells an SSD which data blocks are no longer in use so it can internally clean them. Disabled here (`nodiscard`) because USB enclosures often don't support it reliably. |
| **tmpfs** | A temporary filesystem that lives in RAM. Fast but volatile — everything is lost on reboot. |
| **Overlayroot** | A Debian/Ubuntu package that layers a writable overlay (here, tmpfs) on top of a read-only root filesystem, discarding all changes at reboot. |
| **Initramfs** | Initial RAM filesystem — a small filesystem loaded into memory by the kernel at boot, before the real root filesystem is mounted. Overlayroot hooks in here. |
| **fstab** | `/etc/fstab` — the system file that tells Linux which storage devices to mount at boot and where. |
| **Samba / smbd** | A service that lets Linux share files over the SMB/CIFS protocol, compatible with Windows, macOS, and Linux clients. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages startup, dependencies, and restarts of services. |
| **Docker Compose** | A tool for defining and running multi-container Docker applications using a YAML file. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual observed state). Zero

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:02 AM EST.*
