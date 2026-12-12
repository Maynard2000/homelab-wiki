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

Port `8080` was originally attempted but failed with `address already in use` because a `python3` service already listens on `0.0.0.0:8080`. Port `8088` was chosen as the free alternative.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `sandbox_nginx.yml`

The entire sandbox setup is codified in a single Ansible playbook (`sandbox_nginx.yml`) that runs from `ai-master` over SSH. Here is the task flow:

1. **Ensure Docker is installed** — Uses `ansible.builtin.package` to install `docker.io` with `update_cache: true`.
2. **Add user to docker group** — Appends `maynard` to the `docker` group so the user can run `docker` commands without `sudo`.
3. **Start Docker service** — Enables and starts the `docker` systemd unit so it survives reboots.
4. **Run Nginx container** — Uses `community.docker.docker_container` to pull `nginx:alpine`, bind host port `8088` to container port `80`, and set `restart_policy: unless-stopped`.
5. **Wait for Nginx to respond** — A verification task uses `ansible.builtin.uri` to hit `http://192.168.1.99:8088` from `localhost` (delegated), retrying up to 10 times with a 2-second delay, expecting HTTP `200`.
6. **Report status** — A final `debug` task prints the verification result.

### Inventory & Connection

The inventory file lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An earlier version mistakenly used `ansible_connection: local`, which would have run tasks on `ai-master` instead of the remote Pi — a lesson learned and corrected.

### Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├─ SSH (id_ed25519) ──► sandbox (192.168.1.99)
  │                         ├─ docker.io (systemd)
  │                         └─ nginx_sandbox container
  │                              └─ :8088 → :80 (Nginx)
  │
  └─ HTTP probe (localhost delegate) ──► 192.168.1.99:8088
```

The verification step is deliberately delegated back to `localhost` (the control node) so the HTTP check originates from outside the Pi, confirming the port is reachable on the LAN — not just bound internally.

---

## Lessons Learned & Operational Notes

- **ARM64 image check:** Always verify that container images have `linux/arm64` manifests before deploying. The `nginx:alpine` image does; many others do not.
- **Port conflicts:** A `python3` process occupies port `8080` on the sandbox. Always check `ss -tlnp` before assigning new host ports.
- **Inventory discipline:** The `ansible_connection` must be `ssh` (never `local`) when targeting `192.168.1.99`. This was a documented mistake in the lessons-learned log.
- **Hardware inventory source of truth:** Hardware specs live in `~/homelab-iac/hardware/sandbox.yaml` (`hardware_inventory`). Keep `profile_infra.yaml` declarative for roles and intended services only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ARM64 / aarch64** | 64-bit ARM architecture | The Pi 4 uses ARM64, so container images must have ARM64 variants — x86-only images will fail. |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard 7.4 GB storage (`mmcblk0`). Limited space means lean images (e.g., `alpine`) are preferred. |
| **zram** | Compressed RAM block device | Provides swap in RAM without writing to the slow eMMC card, extending storage life. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely execute tasks on the sandbox over the LAN. |
| **IaC** | Infrastructure as Code | The entire sandbox setup is defined in Git-tracked Ansible playbooks, not manual commands. |
| **MAC** | Media Access Control | The unique hardware address of each network interface (`eth0`, `wlan0`), used for DHCP reservations and network identification. |
| **NUMA** | Non-Uniform Memory Access | The Pi 4 reports two NUMA nodes; relevant for understanding CPU/memory topology on ARM boards. |
| **systemd** | System and Service Manager | Linux init system that manages the `docker` service lifecycle (start on boot, restart on failure). |
| **LAN** | Local Area Network | The `192.168.1.x` private network the sandbox is attached to. |
| **YAML** | Yet Another Markup Language | The format used for Ansible inventories and playbooks. |
| **TLA** | Three-Letter Acronym | A shorthand convention used throughout this wiki for quick reference. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:08 PM EST.*
