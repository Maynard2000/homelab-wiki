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

1. **Ensure Docker is installed** — Uses `ansible.builtin.package` to install `docker.io` with cache update.
2. **Add user to docker group** — Appends `maynard` to the `docker` group via `ansible.builtin.user`.
3. **Start Docker service** — Enables and starts the `docker` systemd unit via `ansible.builtin.service`.
4. **Run Nginx container** — Uses `community.docker.docker_container` to pull `nginx:alpine`, bind port `8088:80`, and set restart policy to `unless-stopped`.
5. **Wait for Nginx to respond** — A `delegate_to: localhost` task polls `http://192.168.1.99:8088` from `ai-master` using `ansible.builtin.uri`, retrying up to 10 times with a 2-second delay until HTTP 200 is returned.
6. **Report verification** — Outputs the final status via `ansible.builtin.debug`.

### Inventory & Connection

The inventory file lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An earlier version mistakenly used `ansible_connection: local`, which would have executed tasks on `ai-master` itself instead of the remote Pi — this was caught and corrected.

### Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├─ SSH (id_ed25519) ──► sandbox (192.168.1.99)
  │                          ├─ docker.io (systemd)
  │                          └─ nginx_sandbox (:8088 → :80)
  │
  └─ HTTP poll ──► 192.168.1.99:8088 (verification)
```

### Hardware Inventory Source of Truth

Hardware specs for the sandbox are stored in `~/homelab-iac/hardware/sandbox.yaml` (the `hardware_inventory`). This file is the **sole source of truth** for hardware details. Playbooks should remain hardware-agnostic, using `ansible_facts`, filesystem `UUID=` labels, and capability checks (e.g., `command -v nvidia-smi`) rather than hardcoding node-specific values.

---

## Lessons Learned & Operational Notes

- **ARM64 image check:** Always verify that container images support `linux/arm64` before deploying to this node. The lessons-learned log (`homelab-iac/docs/LESSONS.md`) enforces this.
- **SSH, never local:** Always confirm `ansible_connection` is set to `ssh` before running playbooks against `192.168.1.99`. A misconfigured `local` connection silently runs tasks on the control node.
- **Port conflicts:** The node runs a `python3` service on port `8080`. Avoid binding containers to that port.
- **`profile_infra.yaml` vs hardware inventory:** Keep `profile_infra.yaml` declarative for roles and intended services. Do not duplicate hardware specs there — that belongs exclusively in `hardware/<node>.yaml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ARM64 / aarch64** | 64-bit ARM architecture | The Pi 4 uses ARM64, so container images must be built for `linux/arm64` — x86 images will not run. |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard storage (`mmcblk0`, 7.4 GB). Limited space means you must be selective about images. |
| **MAC** | Media Access Control | A unique hardware address for each network interface (`eth0`, `wlan0`). Used for DHCP reservations and network identification. |
| **SSH** | Secure Shell | The encrypted protocol Ansible uses to remotely execute commands on the sandbox over the LAN. |
| **YAML** | Yet Another Markup Language | The format used for Ansible inventories, playbooks, and hardware inventory files. |
| **NUMA** | Non-Uniform Memory Access | A memory architecture concept; the Pi 4 reports two NUMA nodes, relevant for performance tuning. |
| **IaC** | Infrastructure as Code | The practice of defining all server configuration (playbooks, inventories, hardware specs) in version-controlled files rather than manual setup. |
| **systemd** | System Daemon | The init system and service manager on Raspberry Pi OS. Docker runs as a systemd unit (`docker.service`). |
| **HTTP** | HyperText Transfer Protocol | The protocol used in the verification step — Ansible polls the Nginx container via HTTP to confirm it's serving traffic. |
| **UUID** | Universally Unique Identifier | A filesystem label used in hardware-agnostic playbooks to reference disks without hardcoding device names like `/dev/sda`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:45 AM EST.*
