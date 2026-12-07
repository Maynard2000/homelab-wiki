# Sandbox Node — Deep Dive

## Overview

The **Sandbox Node** (`sandbox-pi`) is a Raspberry Pi 4 Model B serving as the homelab's container prototyping and staging environment. It sits at `192.168.1.99` on the LAN and is managed remotely via Ansible over SSH from `ai-master`. Its role is to let you test container images, port bindings, and deployment patterns before promoting anything to production nodes like `appliance-pi`.

---

## Hardware Profile

| Attribute | Value |
|---|---|
| **Hostname** | `sandbox` |
| **IP Address** | `192.168.1.99` |
| **Model** | Raspberry Pi 4 Model B Rev 1.5 |
| **Architecture** | `aarch64` (ARM64) |
| **CPU** | Cortex-A72, 4 cores, 1800 MHz |
| **Storage** | `mmcblk0` (7.4 GB eMMC), `zram0` (2 GB compressed swap) |
| **Network (wired)** | `eth0` — up, 1000 Mb/s, MAC `e4:5f:01:9c:47:6f`, driver `bcmgenet` |
| **Network (wireless)** | `wlan0` — down, MAC `e4:5f:01:9c:47:70`, driver `brcmfmac` |
| **GPU** | None detected |
| **PCI Devices** | None |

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

Port `8080` was originally attempted but **rejected** because an existing `python3` service already binds `0.0.0.0:8080` on this node. Port `8088` was chosen as the safe alternative.

---

## How It Is Deployed & Wired Together

### Ansible Inventory & SSH

The sandbox is defined in the inventory at:

```
/home/maynard/.hermes/inventories/sandbox/hosts.yml
```

The inventory uses a standard YAML hierarchy (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: an earlier version used `ansible_connection: local`, which would have executed tasks on `ai-master` instead of remotely on the Pi. Always verify with:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Playbook: `sandbox_nginx.yml`

The full deployment is codified in a single Ansible playbook (`sandbox_nginx.yml`) that targets `hosts: sandbox` with `become: true`. Here is the task flow:

| # | Task | Module | Purpose |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with `update_cache: true` |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to `docker` group (`append: true`) |
| 3 | Start Docker service | `ansible.builtin.service` | Enables and starts the `docker` systemd unit |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, maps `8088:80`, sets `restart_policy: unless-stopped` |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | HTTP check against `http://192.168.1.99:8088`, delegated to `localhost` (`ai-master`) with 10 retries, 2s delay |
| 6 | Report status | `ansible.builtin.debug` | Prints the verified HTTP status code |

### Key Lessons Embedded in the Playbook

- **Module choice matters:** `ansible.builtin.docker_container` does not exist. The correct module is `community.docker.docker_container`.
- **Port mapping syntax:** Docker port mappings must follow `HOST:CONTAINER` format (e.g., `"8088:80"`).
- **Reserved port `8080`:** Always run `ss -tulpn` on the target before assigning sandbox ports. A `python3` service on `sandbox-pi` already occupies `0.0.0.0:8080`.
- **Verification from `ai-master`:** The HTTP health check uses `delegate_to: localhost` with `become: false`, meaning the check runs *on `ai-master`* and reaches across the LAN to `192.168.1.99:8088`. This validates end-to-end network reachability, not just local container health.

### `host_vars` Precedence

A leftover `host_vars` file in the inventory directory once caused variable conflicts. The lesson: keep `host_vars` clean and ensure inventory-level variables are the single source of truth for connection settings.

---

## Data Flow Summary

```
ai-master (Ansible controller)
  │
  ├── SSH (key: id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                        │
  │                                        ├── docker.io (systemd, enabled)
  │                                        │     └── nginx_sandbox container
  │                                        │           └── 0.0.0.0:8088 → 80 (nginx:alpine)
  │                                        │
  │                                        └── python3 service (pre-existing, port 8080)
  │
  └── HTTP check (delegate_to: localhost) ──► http://192.168.1.99:8088
```

---

## Design Principles

1. **Hardware-agnostic playbooks:** Per the lab-runner skills guide, playbooks use `ansible_facts` and capability checks rather than hardcoded hardware paths or interface names, so they survive node migrations.
2. **Sandbox-first workflow:** Test container images and port bindings on `sandbox-pi` before promoting to `appliance-pi` (which runs Alpine Linux with OpenRC — no `systemd`, uses `apk` instead of `apt`).
3. **ARM64 gate:** Every image must support `linux/arm64`. This is enforced as a manual check during playbook design and documented in `LESSONS.md`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:39 AM EST.*
