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
2. **Add user to docker group** — Appends `maynard` to the `docker` group via `ansible.builtin.user`.
3. **Start Docker service** — Enables and starts the `docker` systemd unit via `ansible.builtin.service`.
4. **Run Nginx container** — Uses `community.docker.docker_container` to pull `nginx:alpine`, bind port `8088:80`, and set `restart_policy: unless-stopped`.
5. **Verify Nginx responds** — A `delegate_to: localhost` task hits `http://192.168.1.99:8088` from the control node (`ai-master`), retrying up to 10 times with a 2-second delay, expecting HTTP 200.
6. **Report status** — Outputs the verification result via `ansible.builtin.debug`.

### Inventory & Connection

The inventory file lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An earlier version mistakenly used `ansible_connection: local`, which would have executed tasks on `ai-master` instead of the remote Pi — this was caught and corrected.

### Data Flow Summary

```
ai-master (control node)
  │
  ├─ SSH (id_ed25519) ──► sandbox (192.168.1.99)
  │                          ├─ docker.io (systemd)
  │                          ├─ nginx_sandbox container
  │                          │    └─ :8088 → :80
  │                          └─ python3 (:8080, pre-existing)
  │
  └─ HTTP verify ──► http://192.168.1.99:8088
```

The verification step runs **from** `ai-master` (not from the sandbox itself), confirming that the container is reachable over the LAN, not just localhost.

### Relationship to Other Nodes

The lessons-learned file references a second target node, `appliance-pi` (`192.168.1.167`), running Alpine Linux with OpenRC (no systemd). The sandbox is where you prototype; `appliance-pi` is where hardened, tested configurations get deployed. The two nodes share the same Ansible inventory but require different package managers (`apt` vs `apk`) and service managers (`systemd` vs `OpenRC`).

---

## Key Lessons & Gotchas

- **ARM64 image compatibility** — Always verify that a container image publishes `linux/arm64` manifests before deploying to sandbox.
- **Port conflicts** — Port `8080` is occupied by a pre-existing `python3` service. Check `ss -tlnp` before assigning new port bindings.
- **SSH connection** — Never let `ansible_connection` default to `local` when targeting `192.168.1.99`; always confirm it is set to `ssh`.
- **Hardware inventory** — `~/homelab-iac/hardware/sandbox.yaml` is the sole source of truth for hardware specs. Keep `profile_infra.yaml` declarative for roles and intended services only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ARM64 / aarch64** | 64-bit ARM architecture | The Pi 4 uses ARM64, so container images must have `linux/arm64` builds — x86-only images will fail. |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard 7.4 GB storage (`mmcblk0`). Limited space means you must be selective about images. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely execute tasks on the sandbox over the LAN. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories, playbooks, and hardware inventory files. |
| **HTTP** | HyperText Transfer Protocol | Used in the verification step to confirm Nginx is responding with status 200. |
| **IaC** | Infrastructure as Code | The entire sandbox setup is defined in version-controlled Ansible playbooks, not manual commands. |
| **NUMA** | Non-Uniform Memory Access | Listed in CPU topology; the Pi 4 reports two NUMA nodes, relevant for performance tuning. |
| **MAC** | Media Access Control | Hardware address of each NIC, used for DHCP reservations and network identification. |
| **NIC** | Network Interface Card | `eth0` (wired, active) and `wlan0` (wireless, down) are the two network interfaces. |
| **zram** | Compressed RAM block device | Provides compressed swap in memory, extending the Pi's limited RAM without wearing out eMMC. |
| **systemd** | System and Service Manager | The init system on

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:58 AM EST.*
