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

The entire deployment is codified in a single Ansible playbook targeting the `sandbox` host group. Here's the flow:

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` enables and starts the `docker` systemd unit.
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, maps `8088:80`, and sets `restart_policy: unless-stopped`.
5. **Verify** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` from `localhost` (delegated) until it gets HTTP 200, retrying up to 10 times with a 2-second delay.

### Inventory & Connection

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the key `/home/maynard/.ssh/id_ed25519`. An earlier misconfiguration used `ansible_connection: local`, which would have run tasks on `ai-master` instead of the Pi — this was caught and fixed.

### Data Flow

```
ai-master (Ansible control node)
  │  SSH (port 22, key: id_ed25519)
  ▼
sandbox (192.168.1.99)
  ├── systemd: docker.service (enabled, started)
  └── container: nginx_sandbox
        └── port 8088 (host) → 80 (container)
```

### Hardware Inventory

Hardware specs are stored declaratively in `~/homelab-iac/hardware/sandbox.yaml` (`hardware_inventory`). This file is the **sole source of truth** for hardware facts — never hardcode specs in playbooks. Use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) to keep playbooks hardware-agnostic.

---

## Key Lessons Learned

- **Always verify `ansible_connection` is SSH** before running playbooks against `192.168.1.99`. A `local` connection silently executes on the control node.
- **ARM64 image compatibility** is non-negotiable. Check image manifests before pulling.
- **Port conflicts** on this node are real — `python3` occupies `8080`. Always check `ss -tlnp` before assigning host ports.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The sandbox is provisioned entirely via Ansible playbooks and YAML inventories — no manual SSH config. |
| **SSH** | Secure Shell | The protocol used by `ai-master` to remotely manage `sandbox` over the LAN. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories, playbooks, and hardware inventory files. |
| **eMMC** | embedded MultiMediaCard | The 7.4 GB onboard flash storage on the Pi 4 — limited space means lean images matter. |
| **NUMA** | Non-Uniform Memory Access | The Pi 4 reports two NUMA nodes; relevant for understanding CPU/memory topology on ARM. |
| **MAC** | Media Access Control | The hardware address of each NIC, used for DHCP reservations and network identification. |
| **API** | Application Programming Interface | The `ansible.builtin.uri` module makes an HTTP API call to verify Nginx is responding. |
| **TLA** | Three-Letter Acronym | This section's own naming convention — a self-referential glossary style. |
| **ID** | Identifier | Used in SSH key filenames (`id_ed25519`) and container naming conventions. |
| **NIC** | Network Interface Card | The Pi has two: `eth0` (wired, active) and `wlan0` (wireless, down). |
| **CPU** | Central Processing Unit | The Cortex-A72 quad-core at 1800 MHz — modest but sufficient for container staging. |
| **RAM** | Random Access Memory | Not explicitly listed in the hardware inventory; `zram0` provides compressed swap as a fallback. |
| **DNS** | Domain Name System | Not configured on sandbox; services are accessed by IP, not hostname. |
| **HTTP** | HyperText Transfer Protocol | The protocol used by the verification task to confirm Nginx returns 200 OK. |
| **PID** | Process ID | Referenced when checking `ss -tlnp` for port conflicts — the `-p` flag shows PIDs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:01 PM EST.*
