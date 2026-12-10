# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and CI experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `agx-orin` or `maynard-Z170N-Gaming-5`. Its defining feature is an **immutable root filesystem** backed by `overlayroot`—every reboot wipes all changes, making it ideal for disposable, reproducible experiments.

---

## Hardware & Identity

| Property | Value |
|----------|-------|
| Node | `sandbox` (`192.168.1.99`) |
| Model | Raspberry Pi 4 Model B Rev 1.5 |
| Architecture | aarch64 (ARM64) |
| CPU | Cortex-A72, 4 cores @ 1800 MHz |
| Network | eth0 @ 1000 Mb/s (`bcmgenet`) |
| Storage | 7.4G eMMC (`mmcblk0`) + zram0 |
| Probed | 2026-12-10T06:30:42Z |

**Key Constraint:** Always verify container images support `linux/arm64` before deploying here.

---

## Role in the Homelab

| Role | Purpose |
|------|---------|
| `staging-worker` | Pre-production testing ground |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable overlayroot node |

**Status:** Active, no drift detected. No services formally defined in `profile_infra.yaml`—this node operates as an ad-hoc experimentation target.

---

## Immutable Root

The `sandbox-immutable.yml` playbook configures the node's root filesystem as a **tmpfs overlay**, meaning all writes go to RAM and are discarded on reboot. This makes the node self-healing and ideal for testing.

**How it works:**

- **Package:** `overlayroot` (installed via apt)
- **Config:** `/etc/overlayroot.conf` sets `overlayroot="tmpfs:size=1536m"`
- **Initramfs:** Rebuilt with `update-initramfs -u` so the overlay hook activates at boot
- **Reset:** A simple reboot restores the clean base image—no manual cleanup needed

**To update the base OS:** Run the playbook with `-e overlay_mode=disabled`, reboot, apply patches, then re-enable the overlay.

A verified `reset_sandbox` tool exists in the mutating-tools confirmation gate, which passes the `homelab-iac` inventory and verifies the boot timestamp changes after a reset—ensuring the overlay truly cycles.

---

## Installed Services

### Nginx Container (Ansible-Deployed)

The `sandbox_nginx.yml` playbook deploys a lightweight Nginx instance via Docker:

- **Container Name:** `nginx_sandbox`
- **Image:** `nginx:alpine`
- **Port Mapping:** Host `8088` → Container `80`
- **Restart Policy:** `unless-stopped`
- **User:** `maynard` (added to `docker` group)

**Playbook Flow:**

1. Ensures `docker.io` is installed and the Docker service is started/enabled
2. Adds user `maynard` to the `docker` group
3. Pulls and starts the `nginx:alpine` container with port mapping
4. Runs a health check polling `http://192.168.1.99:8088` until HTTP 200 (10 retries, 2s delay)
5. Reports verification status

> **Note:** Because the root is immutable, this container and its configuration will vanish on reboot unless the base image is updated or the overlay is disabled during deployment.

---

## Deployment & Wiring

All sandbox provisioning flows through the `homelab-iac` repository:

| Component | Source |
|-----------|--------|
| Immutable root config | `playbooks/sandbox-immutable.yml` |
| Nginx container | `playbooks/sandbox_nginx.yml` |
| Node identity | `profile_infra.yaml` + inventory |

**Data flow:**

1. Ansible targets `hosts: sandbox` using the inventory IP `192.168.1.99`
2. Playbooks run with `become: true` (root privileges)
3. The immutable playbook writes `/etc/overlayroot.conf` and rebuilds initramfs
4. The Nginx playbook manages Docker via `community.docker` collections
5. Health checks delegate to `localhost` to avoid self-referencing issues on the Pi

**Operational pattern:** Deploy → test → reboot to reset. If a configuration proves stable, promote it to a production node's playbook rather than persisting it on sandbox.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:06 AM EST.*
