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

The entire sandbox setup is codified in a single Ansible playbook targeting the `sandbox` host group. Here's the task flow:

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present with `update_cache: true`.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` sets `docker` to `started` and `enabled: true` (systemd unit).
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, maps port `8088:80`, and sets `restart_policy: unless-stopped`.
5. **Verify HTTP response** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` from `localhost` (delegated), retrying up to 10 times with a 2-second delay until HTTP 200 is returned.
6. **Report status** — `ansible.builtin.debug` prints the final verification message.

### Inventory & Connection

The Ansible inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An early mistake used `ansible_connection: local`, which would have executed tasks on `ai-master` instead of the remote Pi — this was caught and corrected.

### Data Flow Summary

```
ai-master (Ansible control node)
  │  SSH (id_ed25519)
  ▼
sandbox (192.168.1.99)
  ├── systemd: docker.service (enabled, started)
  └── container: nginx_sandbox
        └── port 8088 → 80 (nginx:alpine)
```

### Lessons Learned (from `LESSONS.md`)

- **Always verify `ansible_connection` is SSH** before running playbooks against `.99` — never `local`.
- **ARM64 image check:** Every container image must support `linux/arm64` or it will fail to pull/run.
- **Port conflicts:** Check for existing listeners (`ss -tlnp`) before assigning host ports. Port `8080` was already occupied by a `python3` process.
- **Hardware inventory is declarative:** `~/homelab-iac/hardware/sandbox.yaml` is the sole source of truth for hardware specs. Playbooks should use `ansible_facts` and capability checks rather than hardcoding hardware assumptions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The sandbox is provisioned entirely via Ansible playbooks and YAML inventories — no manual SSH configuration. |
| **SSH** | Secure Shell | The protocol used by `ai-master` to remotely execute Ansible tasks on the sandbox node. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories, playbooks, and hardware inventory files. |
| **ARM64 / aarch64** | 64-bit ARM Architecture | The Pi 4's CPU architecture; container images must be built for this platform. |
| **eMMC** | embedded MultiMediaCard | The 7.4 GB onboard flash storage on the Raspberry Pi. |
| **zram** | Compressed RAM Swap | Provides swap space in compressed memory, reducing I/O on the slow eMMC. |
| **NIC** | Network Interface Card | The `eth0` (wired) and `wlan0` (wireless) network interfaces on the Pi. |
| **HTTP** | HyperText Transfer Protocol | Used by the verification task to confirm Nginx is responding on port 8088. |
| **RAG** | Retrieval-Augmented Generation | Referenced in recent commits (`sync_rag`, `sync Qdrant`) — the sandbox node's lessons feed into the RAG pipeline. |
| **systemd** | System Daemon | The init system on Raspberry Pi OS that manages the Docker service lifecycle. |
| **NUMA** | Non-Uniform Memory Access | A CPU memory architecture detail probed in the hardware inventory (node0/node1). |
| **MAC** | Media Access Control | The unique hardware address of each network interface, used for DHCP reservations. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:30 PM EST.*
