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

The deployment playbook lives in the homelab IaC repo and executes the following task chain against the `sandbox` host group:

| Step | Task | Module | Notes |
|---|---|---|---|
| 1 | Install Docker | `ansible.builtin.package` | Installs `docker.io`, updates apt cache |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to `docker` group |
| 3 | Start & enable Docker | `ansible.builtin.service` | Ensures Docker survives reboots |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, maps `8088:80` |
| 5 | Verify HTTP response | `ansible.builtin.uri` | Delegates to `localhost` (`ai-master`) |
| 6 | Report status | `ansible.builtin.debug` | Prints final verification message |

**Important module note:** The playbook uses `community.docker.docker_container`, **not** `ansible.builtin.docker_container` (which does not exist). This was another lesson learned during initial setup.

### Verification Flow

The HTTP verification step is deliberately **delegated to `localhost`** (i.e., `ai-master`). This means the check runs from the control node over the LAN to `192.168.1.99:8088`, confirming end-to-end network reachability rather than just local container health. The task retries up to 10 times with a 2-second delay between attempts, giving the container time to initialize.

### Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                   ├── docker.io (systemd service)
  │                                   │     └── nginx_sandbox container
  │                                   │           └── :8088 → :80 (nginx:alpine)
  │                                   └── python3 service on :8080 (pre-existing)
  │
  └── HTTP check (delegate_to: localhost) ──► 192.168.1.99:8088
```

---

## Lessons Learned & Operational Rules

| Rule | Detail |
|---|---|
| **ARM64 only** | All container images must support `linux/arm64` |
| **Avoid port 8080** | Already occupied by a `python3` service on this node |
| **Use `community.docker`** | `ansible.builtin.docker_container` is invalid |
| **Port mapping syntax** | Must be `HOST:CONTAINER` format |
| **Verify inventory** | Always confirm `ansible_connection: ssh`, never `local` |
| **Check `host_vars` precedence** | Leftover `host_vars/` files can silently override inventory settings |
| **Pre-flight port check** | Run `ss -tulpn` on the node before assigning new container ports |

---

## Relationship to Other Nodes

The sandbox is the **staging** counterpart to `appliance-pi` (`192.168.1.167`), which runs Alpine Linux with OpenRC (no systemd) and uses `apk` for package management. Patterns validated on the sandbox — container images, port assignments, restart policies — are promoted to `appliance-pi` only after confirming ARM64 compatibility and LAN reachability. The sandbox exists so mistakes happen here, not in production.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:18 PM EST.*
