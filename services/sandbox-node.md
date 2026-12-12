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

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present with `update_cache: true`.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` sets `docker` to `started` and `enabled: true` (systemd unit).
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, maps `8088:80`, and sets `restart_policy: unless-stopped`.
5. **Verify HTTP 200** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` from `localhost` (delegated), retrying up to 10 times with a 2-second delay.
6. **Report status** — `ansible.builtin.debug` prints the final verification message.

### Inventory & Connection

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML hierarchy (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the key `/home/maynard/.ssh/id_ed25519`. An earlier version used `ansible_connection: local`, which risked executing playbooks on `ai-master` instead of the remote Pi — this was caught and fixed.

### Data Flow Summary

```
ai-master (Ansible control node)
  │  SSH (ed25519 key)
  ▼
sandbox (192.168.1.99)
  ├── systemd: docker.service (enabled, started)
  ├── user: maynard ∈ docker group
  └── container: nginx_sandbox
        └── 0.0.0.0:8088 → container:80 (nginx:alpine)
```

### Relationship to Other Nodes

- **`appliance-pi` (`192.168.1.167`)** runs Alpine Linux with OpenRC (no systemd). Playbooks targeting it must use `community.general.apk` instead of `ansible.builtin.package` and `ansible.builtin.service` with OpenRC semantics.
- **`ai-master`** is the Ansible control node and the origin of all SSH connections. It never runs containers itself for sandbox workloads.

---

## Lessons Learned (Operational Notes)

- **ARM64 image check:** Always verify `linux/arm64` support before pulling images. The Pi 4 cannot run `amd64`-only images.
- **Port conflicts:** A `python3` process occupies port `8080` on the sandbox. Check `ss -tlnp` before assigning new host ports.
- **Inventory syntax:** Use proper YAML `all → children` structure, not play-level list syntax, to avoid accidental local execution.
- **Hardware inventory:** Keep `profile_infra.yaml` declarative for roles and intended services; treat `~/homelab-iac/hardware/<node>.yaml` as the sole source of truth for hardware specs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ARM64 / aarch64** | 64-bit ARM architecture | The Pi 4 uses this instead of x86; all container images must be built for it. |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard flash storage (`mmcblk0`, 7.4 GB usable). Limited space means lean images matter. |
| **zram** | Compressed RAM block device | Provides swap in RAM rather than on slow eMMC, preventing OOM kills under memory pressure. |
| **NUMA** | Non-Uniform Memory Access | The Pi 4's lscpu reports two NUMA nodes; relevant for understanding CPU/memory topology on ARM. |
| **MAC** | Media Access Control | Unique hardware address for each NIC; used for DHCP reservations and network identification. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely execute tasks on the sandbox over the LAN. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories, playbooks, and hardware inventory files. |
| **IaC** | Infrastructure as Code | The entire sandbox is defined in Git-tracked playbooks and inventory files, not manual setup. |
| **HTTP** | HyperText Transfer Protocol | The verification step checks for HTTP 200 on port 8088 to confirm Nginx is serving. |
| **OOM** | Out of Memory | A risk on the Pi's limited RAM; zram helps mitigate but container memory limits should be set. |
| **NIC** | Network Interface Card | `eth0` (wired, 1 Gb/s) and `wlan0` (wireless, currently down) are the two NICs on the Pi. |
| **systemd** | System and Service Manager | Linux init system on the Pi; Docker runs as a systemd unit (`docker.service`). |
| **OpenRC** | Open Run Command | The init system on `appliance-pi`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:15 PM EST.*
