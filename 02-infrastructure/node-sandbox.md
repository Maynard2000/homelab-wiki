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

| Service | Port | Type |
|---|---|---|
| Nginx (`nginx:alpine`) | 8088 | Docker container |
| EE Kanban web | 8088 | systemd (`python3 -m http.server`) |
| Samba (`smbd`) | — | Native, auth for `maynard` |
| Docker | — | Native, enabled via overlay |

The Nginx container maps host port `8088` → container port `80` using the `nginx:alpine` image with an `unless-stopped` restart policy. The EE Kanban static web server runs as a dedicated systemd unit (`ee-kanban-web.service`) serving from `/srv/ee-workspace/web` on port `8088`.

### Samba Share

An authenticated Samba share `[ee-workspace]` is configured at `/srv/ee-workspace`, restricted to user `maynard` with `force user = maynard`. File masks are set to `0664` / `0775` for group-writable collaboration.

### Working Inside the Immutable Root

Because the root resets on reboot, persistent system changes (enabling services, fstab entries) must be written into the **base image** via `overlayroot-chroot`. This command enters the underlying read-only rootfs from within the running overlay, allowing permanent edits:

```bash
overlayroot-chroot /bin/bash -c 'systemctl enable docker.service smbd.service'
```

The `setup_sandbox_ssd.yml` playbook uses this pattern to persist the SSD mount in `/etc/fstab` inside the base image.

---

## Deployment & Wiring

### Boot Sequence

1. **Initramfs** loads the `overlayroot` hook, mounting the tmpfs overlay.
2. **Kernel** applies `usb-storage.quirks=174c:55aa:u` from `cmdline.txt`.
3. **systemd** mounts `/mnt/ssd` from the fstab entry (persisted in base image).
4. **Services** start: Docker, smbd, `ee-kanban-web`.

### Key Deployment Steps

| Step | Playbook | Action |
|---|---|---|
| 1 | `sandbox-immutable.yml` | Install overlayroot, write config, rebuild initramfs |
| 2 | `fix_sandbox_usb_quirk.yml` | Patch `cmdline.txt`, reboot |
| 3 | `setup_sandbox_ssd.yml` | Format ext4, mount, persist fstab |
| 4 | `enable_sandbox_services.yml` | Enable docker/smbd in base, start them |
| 5 | `sandbox_nginx.yml` | Pull image, run container, verify HTTP 200 |
| 6 | `deploy_ee_kanban_sandbox.yml` | Samba config + Kanban systemd unit |

### systemd Units

The `ee-kanban-web.service` unit runs as user `maynard`, executes `/usr/bin/python3 -m http.server 8088` from the workspace web directory, and is configured with `Restart=always` for resilience. It is enabled via `WantedBy=multi-user.target`.

### Drift Status

Per `profile_infra.yaml`, the sandbox reports **zero drift** — all defined roles match detected reality, and the node status is `active` across defined, detected, and future states. No services are formally registered in the node YAML's service list, indicating they are managed at the playbook level rather than tracked in the infrastructure profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and ship code changes. |
| **tmpfs** | A temporary filesystem stored in RAM; fast but volatile (cleared on reboot). |
| **overlayroot** | A Debian package that layers a writable overlay on a read-only root filesystem, discarding changes on reboot. |
| **initramfs** | Initial RAM filesystem — a minimal filesystem loaded into memory during early boot to prepare the real root. |
| **ext4** | Fourth Extended filesystem — a standard Linux journaling filesystem. |
| **TRIM** | A command that tells SSDs which data blocks are no longer in use, enabling internal garbage collection. |
| **fstab** | `/etc/fstab` — the file that tells Linux which storage devices to mount at boot and where. |
| **systemd** | The default init system and service manager on modern Linux distributions. |
| **Samba (smbd)** | Software that lets Linux share files over SMB/CIFS protocol, compatible with Windows. |
| **Nginx** | A high-performance web server and reverse proxy, commonly run in lightweight containers. |
| **Docker** | A platform for running applications in isolated containers with their own filesystems and networks. |
| **drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure. |
| **IaC** | Infrastructure as Code — managing servers through declarative, version-controlled configuration files. |
| **UD** | In model filenames, "Unsloth Dynamic" — a quantization method that selectively prunes weights. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:12 AM EST.*
