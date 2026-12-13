# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi serving as the homelab's staging and CI sandbox environment. Its defining architectural characteristic is an **immutable root filesystem** — all changes to the base OS are ephemeral and reset on reboot. This makes it ideal for testing Ansible playbooks, validating container deployments, and experimenting with services without risking permanent configuration drift.

The node runs **overlayroot** in tmpfs mode (`tmpfs:size=1536m`), meaning the root filesystem is a RAM-backed overlay on top of a read-only base image. Persistent data lives on an externally attached USB SSD mounted at `/mnt/ssd`. This separation of ephemeral OS state from persistent storage is the core design principle.

### Roles

| Role | Description |
|------|-------------|
| `staging-worker` | Pre-production testing target |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable OS environment |

The node is registered, active, and shows **zero drift** between defined and detected state. No LLM models are loaded — this is not an inference node.

---

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook handles formatting, mounting, and persisting the fstab entry. Because the root filesystem is read-only, the fstab write is performed inside the overlay via `overlayroot-chroot`:

```bash
overlayroot-chroot /bin/bash -c '
  grep -q "LABEL=ee-ssd" /etc/fstab || \
  echo "LABEL=ee-ssd /mnt/ssd ext4 defaults,noatime,nofail 0 2" >> /etc/fstab
'
```

Mount options are `defaults,noatime,nofail` — `noatime` reduces write amplification on the SSD, and `nofail` prevents boot hangs if the drive is absent.

### USB Quirk Fix

The `fix_sandbox_usb_quirk.yml` playbook adds a kernel-level USB quirk to `/boot/firmware/cmdline.txt`:

```
usb-storage.quirks=174c:55aa:u
```

This forces the ASMedia bridge into UAS (USB Attached SCSI) mode, resolving enumeration or stability issues with the SSD enclosure. The playbook triggers a reboot (120 s timeout) to apply the change.

### Service Persistence on Read-Only Root

Because the root filesystem resets on reboot, enabling services requires writing inside the overlay. The `enable_sandbox_services.yml` playbook uses `overlayroot-chroot` to run `systemctl enable docker.service smbd.service`, then starts them immediately. This pattern is repeated for any service that must survive reboots.

### Deployed Services

| Service | Port | Mechanism |
|---------|------|-----------|
| Samba (`smbd`) | 445 | Authenticated share for `maynard` |
| EE Kanban Web | 8088 | Python `http.server` systemd unit |
| Nginx (Docker) | 8088→80 | `nginx:alpine` container |

The Samba share (`deploy_ee_kanban_sandbox.yml`) exposes `/srv/ee-workspace` with `guest ok = no`, restricted to user `maynard` with `force user = maynard` and create masks of `0664`/`0775`.

The Kanban web server runs as a systemd unit (`ee-kanban-web.service`) executing `python3 -m http.server 8088` from the workspace's `web/` directory, with `Restart=always`.

The Nginx deployment (`sandbox_nginx.yml`) runs `nginx:alpine` in Docker with port mapping `8088:80`, a restart policy of `unless-stopped`, and a post-deploy health check that polls `http://<host>:8088` until HTTP 200 (10 retries, 2 s delay).

---

## Deployment & Wiring

### Playbook Execution Order

| # | Playbook | Purpose |
|---|----------|---------|
| 1 | `fix_sandbox_usb_quirk.yml` | Kernel USB quirk + reboot |
| 2 | `setup_sandbox_ssd.yml` | Format, mount, persist SSD |
| 3 | `sandbox-immutable.yml` | Enable overlayroot + reboot |
| 4 | `enable_sandbox_services.yml` | Docker & Samba persistence |
| 5 | `deploy_ee_kanban_sandbox.yml` | Samba share + Kanban web |
| 6 | `sandbox_nginx.yml` | Nginx container + health check |

All playbooks target `hosts: sandbox` with `become: true` (root privileges). The IaC repository lives at `~/homelab-iac` and the inventory is sourced from `~/homelab-iac/inventory.json`.

### Key Ports

| Port | Service | Protocol |
|------|---------|----------|
| 8088 | Kanban web / Nginx | HTTP |
| 445 | Samba (SMB) | SMB/CIFS |
| 22 | SSH | SSH |

### Systemd Units

- **`ee-kanban-web.service`** — static file server on port 8088, user `maynard`, `Restart=always`, `WantedBy=multi-user.target`.
- **`docker.service`** — standard Docker daemon, enabled via overlayroot-chroot.
- **`smbd.service`** — Samba daemon, enabled via overlayroot-chroot.

### Operational Notes

- **Updating the base OS**: Run `sandbox-immutable.yml` with `-e overlay_mode=disabled`, reboot, apply `apt` updates, then re-run with the default `tmpfs:size=1536m` value and reboot again.
- **Docker Compose projects** (e.g., `ee-kanban`) are stored on `/mnt/ssd` and launched with `docker compose up -d` from that directory.
- **Drift status**: Currently `none` — defined and detected states are in sync.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **SMB/CIFS** | Server Message Block / Common Internet File System — the network file-sharing protocol used by Samba. |
| **SSD** | Solid-State Drive — flash-based storage with no moving parts. |
| **UAS** | USB Attached SCSI — a faster USB protocol that replaces the older Bulk-Only Transport for SCSI devices. |
| **YAML** | Yet Another Markup Language — the human-readable format used for Ansible playbooks and configuration files. |
| **IaC** | Infrastructure as Code — managing servers through declarative, version-controlled files rather than manual setup. |
| **fstab** | File System Table — the Linux config file (`/etc/fstab`) listing which drives mount where at boot. |
| **initramfs** | Initial RAM Filesystem — a temporary root filesystem loaded into memory during early boot to prepare the real root. |
| **tmpfs** | Temporary Filesystem — a RAM-backed filesystem whose contents vanish on reboot. |
| **overlayroot** | A Debian/Ubuntu mechanism that layers a

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:37 PM EST.*
