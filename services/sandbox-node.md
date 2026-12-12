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

The entire sandbox setup is codified in a single Ansible playbook (`sandbox_nginx.yml`) that runs from `ai-master` over SSH. Here is the task flow:

1. **Ensure Docker is installed** — Uses `ansible.builtin.package` to install `docker.io` with `update_cache: true`.
2. **Add user to docker group** — Appends `maynard` to the `docker` group via `ansible.builtin.user`.
3. **Start Docker service** — Enables and starts the `docker` systemd unit via `ansible.builtin.service`.
4. **Run Nginx container** — Uses `community.docker.docker_container` to pull `nginx:alpine`, bind host port `8088` to container port `80`, and set `restart_policy: unless-stopped`.
5. **Wait for Nginx to respond** — A retry loop (`retries: 10`, `delay: 2`) polls `http://192.168.1.99:8088` via `ansible.builtin.uri`, delegated to `localhost`, expecting HTTP 200.
6. **Report status** — Prints the verification result.

### Inventory & Connection

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An early mistake used `ansible_connection: local`, which would have executed tasks on `ai-master` itself instead of reaching the Pi — this was caught and corrected.

### Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├─ SSH (id_ed25519) ──► sandbox (192.168.1.99)
  │                         ├─ docker.io (systemd)
  │                         ├─ nginx_sandbox container
  │                         │    └─ :8088 → :80
  │                         └─ python3 :8080 (pre-existing)
  │
  └─ HTTP probe ──► 192.168.1.99:8088 (verification)
```

### Hardware Inventory Source of Truth

Hardware specs are stored in `~/homelab-iac/hardware/sandbox.yaml` (`hardware_inventory`). This file is the sole source of truth for hardware details — CPU lines, block devices, NIC info, and probe timestamps. Playbooks should remain hardware-agnostic, using `ansible_facts`, filesystem `UUID=` labels, and capability checks rather than hardcoding node-specific values.

---

## Lessons Learned & Operational Notes

- **ARM64 image check:** Always verify that container images support `linux/arm64` before deploying to this node.
- **SSH connection:** Always confirm `ansible_connection` is set to `ssh` (never `local`) before running playbooks against `192.168.1.99`.
- **Port conflicts:** Check for existing listeners before assigning host ports. The `python3` service on `:8080` is a known occupant.
- **Companion node:** The production counterpart is `appliance-pi` (`192.168.1.167`), which runs Alpine Linux with OpenRC (no systemd) and uses `community.general.apk` for package management.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ARM64 / aarch64** | 64-bit ARM architecture | The Pi 4 uses ARM64, so every Docker image must have an `linux/arm64` variant — x86-only images will fail. |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard flash storage (`mmcblk0`, 7.4 GB). Limited space means lean images matter. |
| **NIC** | Network Interface Controller | The physical network hardware (`eth0`, `wlan0`). `eth0` at 1000 Mb/s is the active connection. |
| **MAC** | Media Access Control | Unique hardware address for each NIC, used for DHCP reservations and network identification. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely execute tasks on the sandbox over the network. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories, playbooks, and hardware inventory files. |
| **IaC** | Infrastructure as Code | The practice of defining all server configs in version-controlled files (playbooks, YAML) rather than manual setup. |
| **NUMA** | Non-Uniform Memory Access | A memory architecture detail; the Pi 4 reports two NUMA nodes but shares memory uniformly — relevant for performance tuning. |
| **systemd** | System Daemon | The init system and service manager on Raspberry Pi OS. Docker runs as a systemd unit (`docker.service`). |
| **OpenRC** | Open Run Control | The init system on Alpine Linux (`appliance-pi`). Unlike systemd, it uses different service commands — a key difference between sandbox and production nodes. |
| **HTTP 200** | Hypertext Transfer Protocol — OK status | The success response code the Ansible playbook waits for

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:30 AM EST.*
