# Sandbox Node — Deep Dive

## Overview

The **Sandbox Node** (`sandbox-pi`) is a Raspberry Pi 4 Model B serving as the homelab's container prototyping and staging environment. It sits at `192.168.1.99` on the LAN and is managed remotely via Ansible over SSH from `ai-master`. Its role is to let you test container images, port bindings, and deployment patterns before promoting anything to production nodes.

---

## Hardware Profile

| Attribute | Value |
|---|---|
| **Node** | `sandbox` (`192.168.1.99`) |
| **Model** | Raspberry Pi 4 Model B Rev 1.5 |
| **Architecture** | `aarch64` (ARM64) |
| **CPU** | Cortex-A72, 4 cores, 1800 MHz |
| **Storage** | `mmcblk0` (7.4 GB eMMC), `zram0` (compressed swap) |
| **Network (wired)** | `eth0` — up, 1000 Mb/s, MAC `e4:5f:01:9c:47:6f` |
| **Network (wireless)** | `wlan0` — down, MAC `e4:5f:01:9c:47:70` |

> **Key constraint:** Because this is ARM64, every container image pulled onto this node **must** support `linux/arm64`. This is a hard rule logged in the lessons-learned file and enforced during playbook design.

---

## What Is Installed & Configured

### 1. Docker Engine

Docker is installed via the `docker.io` package and configured as a systemd service that starts on boot. The user `maynard` is added to the `docker` group so containers can be managed without `sudo`.

### 2. Nginx Container (`nginx_sandbox`)

A single Nginx container is deployed as a staging test workload:

| Setting | Value |
|---|---|
| **Container name** | `nginx_sandbox` |
| **Image** | `nginx:alpine` |
| **Host port** | `8088` |
| **Container port** | `80` |
| **Restart policy** | `unless-stopped` |

Port `8080` was originally attempted but failed with `address already in use` because a `python3` service already listens on `0.0.0.0:8080`. Port `8088` was chosen as the working alternative.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `sandbox_nginx.yml`

The entire node setup is codified in a single Ansible playbook targeting the `sandbox` host group:

1. **Ensure Docker is installed** — `ansible.builtin.package` installs `docker.io` with cache update.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` enables and starts the `docker` systemd unit.
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, starts it with port mapping `8088:80` and `unless-stopped` restart policy.
5. **Verify Nginx responds** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` for HTTP 200 (up to 10 retries, 2s delay), delegated to `localhost`.
6. **Report status** — Debug message confirms verification.

### Inventory & SSH Connectivity

- **Inventory file:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml`
- **Structure:** Standard YAML `all → children → sandbox / appliance` hierarchy.
- **SSH key:** `/home/maynard/.ssh/id_ed25519_homelab`
- **Connection:** SSH (not local). A prior mistake used `ansible_connection: local`, which risked executing tasks on `ai-master` instead of the Pi. This was corrected and the pattern verified with `ansible -i ... sandbox -m ping`.

### Reset Sandbox Tool (`reset_sandbox.py`)

A dedicated tool exists for resetting the sandbox to a clean state using its immutable overlayroot filesystem:

1. **Locates the sandbox node** from the `homelab-iac` inventory (`~/homelab-iac/inventory.ini`).
2. **Records boot timestamp** via `uptime -s` over SSH before reset.
3. **Triggers a reboot** via Ansible.
4. **Verifies boot timestamp change** after reboot to confirm the overlayroot reset took effect.

This tool is gated behind a confirmation step in the mutating-tools pipeline (`reset_sandbox` was added to the confirmation gate per commit `e79e263`).

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │         │
  │         ├── Docker Engine (systemd: docker.service)
  │         │       └── nginx_sandbox container (:8088 → :80)
  │         │
  │         └── overlayroot (immutable FS, reset via reboot)
  │
  └── homelab-iac/
        ├── inventory.ini (node registry)
        ├── sandbox.yaml (hardware profile)
        └── docs/LESSONS.md (engineering log)
```

---

## Lessons Learned (Key Entries)

- **Port conflict on 8080:** A `python3` service occupies `0.0.0.0:8080`. Always check `ss -tlnp` before assigning container ports.
- **Inventory syntax:** Use standard YAML group structure with explicit SSH connection — never `ansible_connection: local` for remote nodes.
- **ARM64 images only:** All container images must have `linux/arm64` manifests.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:59 PM EST.*
