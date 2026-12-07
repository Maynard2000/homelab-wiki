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

before running any new staging playbooks.

### Playbook: `sandbox_nginx.yml`

The deployment playbook (`sandbox_nginx.yml`) targets `hosts: sandbox` with `become: true` and executes five tasks in sequence:

| # | Task | Module | Purpose |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with `update_cache: true` |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to `docker` group (`append: true`) |
| 3 | Start Docker service | `ansible.builtin.service` | Ensures `docker` is `started` and `enabled` (systemd) |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, maps `8088:80`, sets `restart_policy: unless-stopped` |
| 5 | Verify HTTP response | `ansible.builtin.uri` | Polls `http://192.168.1.99:8088` from `localhost` (delegated), retries up to 10× with 2 s delay |

**Important module note:** The container task uses `community.docker.docker_container`, **not** `ansible.builtin.docker_container` (which does not exist). This was a documented mistake in the lessons-learned log.

### Verification Flow

The final verification task is **delegated to `localhost`** (`ai-master`) with `become: false`. This means the HTTP check originates from the control node across the LAN, confirming end-to-end reachability rather than just a local loopback test. The task registers `nginx_status`, retries until it receives HTTP `200`, and then prints a debug message confirming the container is live.

### Port Reservation Rules

| Port | Status on `sandbox-pi` | Reason |
|---|---|---|
| `8080` | **Occupied** | `python3` service binds `0.0.0.0:8080` |
| `8088` | **Available — in use by `nginx_sandbox`** | Chosen as safe alternative |

Before assigning any new sandbox port, run `ss -tulpn` on the node to check for conflicts. This is a standing rule in the lessons-learned file.

### Data Flow Summary

```
ai-master (control node)
  │
  │  SSH (id_ed25519_homelab)
  ▼
sandbox-pi (192.168.1.99)
  ├── systemd: docker.service (enabled, started)
  ├── Docker Engine (docker.io)
  │     └── nginx_sandbox container
  │           ├── image: nginx:alpine (linux/arm64)
  │           ├── port mapping: 8088 → 80
  │           └── restart: unless-stopped
  └── python3 service (port 8080 — pre-existing)
```

### Key Lessons Encoded in This Node

1. **ARM64 image compatibility** — always verify `linux/arm64` support before pulling.
2. **SSH, never local** — inventory must use `ansible_connection: ssh` to avoid accidental local execution.
3. **Port hygiene** — check `ss -tulpn` before binding; `8080` is reserved.
4. **Correct module names** — use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
5. **Delegated verification** — HTTP checks run from `ai-master` via `delegate_to: localhost` to confirm LAN-level reachability.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:01 AM EST.*
