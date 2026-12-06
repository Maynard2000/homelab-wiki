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

The full deployment is captured in a single Ansible playbook (`sandbox_nginx.yml`) that runs against the `sandbox` host group with `become: true`. Here is the task flow in order:

| # | Task | Module | What It Does |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` via the system package manager, updating the cache first. |
| 2 | Add user to docker group | `ansible.builtin.user` | Appends `maynard` to the `docker` group so container commands work without `sudo`. |
| 3 | Start Docker service | `ansible.builtin.service` | Ensures the `docker` systemd unit is `started` and `enabled` on boot. |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, starts it with port mapping `8088:80`, and sets `restart_policy: unless-stopped`. |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | Hits `http://192.168.1.99:8088` from `ai-master` (via `delegate_to: localhost`), retrying up to 10 times with a 2-second delay, expecting HTTP 200. |
| 6 | Report status | `ansible.builtin.debug` | Prints a confirmation message with the verified port and HTTP status code. |

### Key Design Decisions & Lessons Learned

| Decision | Rationale |
|---|---|
| **`community.docker.docker_container`** (not `ansible.builtin.docker_container`) | The built-in module does not exist; the community collection is the correct source. |
| **Port `8088` instead of `8080`** | `8080` is occupied by a `python3` service on the node. Always run `ss -tulpn` before assigning sandbox ports. |
| **`delegate_to: localhost` for HTTP check** | The verification runs from `ai-master` to confirm end-to-end LAN reachability, not just local container health. |
| **`pull: true` on the container task** | Forces a fresh image pull, ensuring the latest ARM64-compatible layers are used. |
| **`host_vars` precedence** | A leftover `host_vars` file once caused variable overrides; always audit `host_vars/` directories when debugging unexpected behavior. |

### Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├─ SSH (key: id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                      │
  │                                      ├─ docker.io (systemd service)
  │                                      │    └─ nginx_sandbox container
  │                                      │         └─ 0.0.0.0:8088 → container:80
  │                                      │
  │                                      ├─ python3 service (port 8080, pre-existing)
  │                                      │
  │                                      └─ eth0 (1000 Mb/s, LAN)
  │
  └─ HTTP check ──► http://192.168.1.99:8088 (delegate_to: localhost)
```

### Hardware Agnosticism

Per the homelab's flux-resilient playbook rules, hardware specs for this node are stored in `~/homelab-iac/hardware/sandbox.yaml` (generated by `hardware_inventory` and `discover_nodes`) and are **never hardcoded** into playbooks. Playbooks use `ansible_facts` and capability checks so they survive hardware swaps or node migrations without edits. The `sandbox.yaml` file is the sole source of truth for live specs like CPU count, block devices, and NIC state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:55 UTC.*
