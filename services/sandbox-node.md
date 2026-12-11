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
2. **Add user to docker group** — Uses `ansible.builtin.user` to append `maynard` to the `docker` group.
3. **Start Docker service** — Uses `ansible.builtin.service` to enable and start the `docker` systemd unit.
4. **Run Nginx container** — Uses `community.docker.docker_container` to pull `nginx:alpine`, bind port `8088:80`, and set `restart_policy: unless-stopped`.
5. **Wait for Nginx to respond** — Uses `ansible.builtin.uri` with `delegate_to: localhost` to poll `http://192.168.1.99:8088` until it returns HTTP 200 (up to 10 retries, 2-second delay).
6. **Report status** — Prints a debug message confirming the verification result.

### Inventory & Connection

The inventory file lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An earlier version mistakenly used `ansible_connection: local`, which would have executed tasks on `ai-master` instead of the remote Pi — this was caught and fixed.

### Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├─ SSH ──► sandbox (192.168.1.99)
  │            ├─ docker.io (systemd service)
  │            └─ nginx_sandbox container (:8088 → :80)
  │
  └─ HTTP poll ──► 192.168.1.99:8088 (verification)
```

The playbook is idempotent: re-running it will not recreate the container if it already exists and is running, and the `pull: true` flag ensures the latest image layers are fetched.

---

## Lessons Learned & Operational Notes

- **ARM64 image verification** is mandatory before deploying any container. The lessons-learned log (`homelab-iac/docs/LESSONS.md`) enforces this.
- **Port conflicts** are a recurring issue on shared hardware. Always check `ss -tlnp` before binding a new port.
- **Inventory hygiene:** Always verify `ansible_connection` is set to `ssh` (never `local`) before running playbooks against `192.168.1.99`.
- The `appliance-pi` (`192.168.1.167`) runs Alpine Linux with OpenRC (no systemd) and uses `community.general.apk` for package management — a different pattern from the sandbox's `docker.io` + systemd approach.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ARM64 / aarch64** | 64-bit ARM architecture | The Pi 4 uses ARM64, so x86-only container images will not run. Every image must be multi-arch or ARM64-native. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely execute tasks on the sandbox node. Misconfiguring it (e.g., `local` instead of `ssh`) causes tasks to run on the wrong machine. |
| **TLA** | Three-Letter Acronym | General shorthand used throughout homelab documentation for quick reference. |
| **IaC** | Infrastructure as Code | The entire sandbox setup is defined in version-controlled Ansible playbooks rather than manual commands, enabling reproducibility and auditability. |
| **YAML** | Yet Another Markup Language | The configuration format used for Ansible inventories and playbooks. |
| **PID** | Process ID | Relevant when debugging port conflicts — `ss -tlnp` shows which PID holds a port. |
| **HTTP** | HyperText Transfer Protocol | Used by the verification task to confirm Nginx is responding with a 200 status code. |
| **MAC** | Media Access Control | Hardware address of the Pi's network interfaces, used for DHCP reservations and network identification. |
| **NUMA** | Non-Uniform Memory Access | Listed in CPU topology; on the Pi 4 this is largely nominal but appears in `lscpu` output. |
| **eMMC** | embedded MultiMediaCard | The Pi 4's onboard storage (7.4 GB here). Limited space means container images should be kept lean (e.g., `alpine` variants). |
| **zram** | Compressed RAM block device | Provides swap in RAM rather than on slow eMMC, improving resilience under memory pressure. |
| **NIC** | Network Interface Controller | The `eth0` and `wlan0` hardware; `eth0` at 1000 Mb/s is the active connection. |
| **RAG** | Retrieval-Augmented Generation |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:42 AM EST.*
