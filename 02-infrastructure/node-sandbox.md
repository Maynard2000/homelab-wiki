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

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook installs the `overlayroot` package and writes `/etc/overlayroot.conf`:

```ini
overlayroot_cfgdisk="disabled"
overlayroot="tmpfs:size=1536m"
```

After configuration, `update-initramfs -u` rebuilds the initramfs so the overlayroot hook activates at boot. To update the base OS, you must temporarily disable the overlay (`-e overlay_mode=disabled`), reboot, apply patches, then re-enable.

### USB SSD Storage

A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 with label `ee-ssd` and mounted at `/mnt/ssd`. The `setup_sandbox_ssd.yml` playbook formats and mounts the SSD, ensuring it persists across reboots.

### Services

The `enable_sandbox_services.yml` playbook configures and starts Docker and Samba services, ensuring they are enabled and running. It also starts an ee-kanban-web container using Docker Compose.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

| Service | Port | Description |
|---------|------|-------------|
| Nginx   | 8088 | Web server  |
| Samba   | 445  | File sharing  |
| ee-kanban-web | 8088 | Static web server |

### systemd

The `enable_sandbox_services.yml` playbook ensures that Docker and Samba services are enabled and running. It also starts the ee-kanban-web container using Docker Compose.

### Playbooks

- `sandbox-immutable.yml`: Configures the immutable root filesystem using `overlayroot`.
- `setup_sandbox_ssd.yml`: Formats and mounts the USB SSD.
- `enable_sandbox_services.yml`: Configures and starts Docker, Samba, and the ee-kanban-web container.
- `fix_sandbox_usb_quirk.yml`: Enables a USB storage quirk for the ASMedia SSD and reboots the node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **overlayroot**: A tool that allows the root filesystem to be made immutable by overlaying a writable layer on top of a read-only base image.
- **tmpfs**: A temporary file system that stores data in volatile memory (RAM). It is useful for creating temporary storage or for caching data.
- **USB SSD**: A solid-state drive connected to a computer via a USB interface.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Samba**: A software suite that provides file and print services over a network using the SMB/CIFS protocol.
- **systemd**: A system and service manager for Linux operating systems. It is designed to be lightweight and fast, and it is used by many modern Linux distributions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:23 AM EST.*
