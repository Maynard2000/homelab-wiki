# Sandbox Node — Deep Dive

## Overview

The **Sandbox Node** (`sandbox`) is a Raspberry Pi 4 Model B serving as the homelab's container prototyping and staging environment. It sits at `192.168.1.99` on the LAN and is managed remotely via Ansible over SSH from `ai-master`. Its role is to let you test container images, port bindings, and deployment patterns before promoting anything to production nodes.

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

Port `8080` was originally attempted but failed with `address already in use` because a `python3` service already listens on `0.0.0.0:8080`. Port `8088` was chosen as the next available binding.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `sandbox_nginx.yml`

The entire sandbox setup is codified in a single Ansible playbook. Here is the task flow:

1. **Ensure Docker is installed** — Uses `ansible.builtin.package` to install `docker.io` with `update_cache: true`.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` starts and enables the `docker` systemd unit.
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, maps port `8088→80`, and sets `restart_policy: unless-stopped`.
5. **Verify Nginx responds** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` up to 10 times (2-second delay) expecting HTTP 200. This task runs with `delegate_to: localhost` so the check originates from `ai-master`, not the sandbox itself.
6. **Report status** — A debug message confirms the verification result.

### Inventory & Connection

The sandbox inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An earlier version mistakenly used `ansible_connection: local`, which would have run tasks on `ai-master` instead of the remote Pi — this was caught and fixed.

### Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├── SSH (port 22) ──► sandbox (192.168.1.99)
  │                        ├── docker.service (systemd)
  │                        └── nginx_sandbox container
  │                              └── :8088 → :80 (Nginx)
  │
  └── HTTP (port 8088) ──► verification probe (delegate_to: localhost)
```

### Hardware Inventory File

The canonical hardware spec is stored in `~/homelab-iac/hardware/sandbox.yaml`. This file is the **sole source of truth** for hardware details — it is probed and updated automatically (last probe: `2026-12-10T06:30:42Z`). Playbooks should remain hardware-agnostic, using `ansible_facts` and capability checks rather than hardcoding specs.

---

## Lessons Learned & Gotchas

- **ARM64 image compatibility:** Always verify that container images publish `linux/arm64` manifests before deploying to this node.
- **Port conflicts:** A `python3` service occupies port `8080`. Check for existing listeners before assigning new host ports.
- **SSH connection:** Always confirm `ansible_connection` is set to `ssh` (never `local`) before running playbooks against `192.168.1.99`.
- **Companion node:** The `appliance-pi` (`192.168.1.167`) runs Alpine Linux with OpenRC (no systemd). Playbooks targeting that node must use `community.general.apk` and `ansible.builtin.service` with OpenRC semantics — do not reuse sandbox playbooks directly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ARM64 / aarch64** | 64-bit ARM architecture | The Pi 4 uses ARM64, not x86. Container images must have matching architecture builds or they won't run. |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard flash storage (7.4 GB here). Limited space means you must be selective about images. |
| **MAC** | Media Access Control | A unique hardware address for each network interface, used for DHCP reservations and network identification. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely execute tasks on the sandbox over the network. |
| **YAML** | Yet Another Markup Language | The format used for Ansible inventories, playbooks, and hardware inventory files. |
| **IaC** | Infrastructure as Code | The practice of defining server and container configs in version-controlled files (playbooks, YAML) rather than manual setup. |
| **NUMA** | Non-Uniform Memory Access | A memory architecture concept; the Pi 4 reports two NUMA nodes but in practice shares memory uniformly on this SoC. |
| **SoC** | System on a Chip | The Raspberry Pi 4's BCM2711 chip integrates CPU, GPU, network, and I/O on a single die. |
| **HTTP** | HyperText Transfer Protocol | The protocol used by the verification task to confirm Nginx is responding with a 200 status code. |
| **systemd** | System Daemon | The init system and service manager on Raspberry Pi OS; Docker runs as a systemd unit that starts on boot. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:13 AM EST.*
