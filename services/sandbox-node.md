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

The deployment is driven by a single Ansible playbook (`sandbox_nginx.yml`) that targets `hosts: sandbox` with `become: true`. Here is the full task flow:

| # | Task | Module | What It Does |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with `update_cache: true` |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to the `docker` group (`append: true`) |
| 3 | Start Docker service | `ansible.builtin.service` | Ensures `docker` is `started` and `enabled` (survives reboot) |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, starts it with port mapping `8088:80`, sets `restart_policy: unless-stopped` |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | HTTP GET to `http://192.168.1.99:8088`, expects status `200`, retries up to 10 times with 2-second delays |
| 6 | Report status | `ansible.builtin.debug` | Prints the verified HTTP status code |

**Important detail on Task 5:** The HTTP check uses `delegate_to: localhost` with `become: false`. This means the verification request is sent *from `ai-master`* (the Ansible control node) over the LAN to `192.168.1.99:8088`, not from the Pi itself. This validates true end-to-end network reachability rather than just a local loopback check.

### Module Gotchas Discovered

Two critical lessons were logged during initial deployment:

1. **`ansible.builtin.docker_container` does not exist.** The correct fully-qualified collection name is `community.docker.docker_container`. Using the wrong namespace causes an immediate playbook failure.
2. **Docker port mappings must use `HOST:CONTAINER` syntax** (e.g., `"8088:80"`), not the reverse.

### Port Reservation Map

| Port | Status on `sandbox-pi` | Notes |
|---|---|---|
| `8080` | **Occupied** | `python3` service binds `0.0.0.0:8080` — do not reuse |
| `8088` | **Allocated** | `nginx_sandbox` container (host `8088` → container `80`) |

Before assigning new sandbox ports, always run `ss -tulpn` on the node to check for conflicts.

### `host_vars` Precedence

A leftover `host_vars/` directory under the sandbox inventory path caused variable override issues during early setup. The lesson: keep `host_vars` clean and ensure no stale files shadow inventory-level or group-level variables.

---

## Data Flow Summary

```
ai-master (Ansible control node)
  │
  ├── SSH (key: id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       │
  │       ├── systemd: docker.service (enabled, started)
  │       │       │
  │       │       └── nginx_sandbox container
  │       │             ├── image: nginx:alpine (ARM64)
  │       │             ├── listens on container port 80
  │       │             └── mapped to host port 8088
  │       │
  │       └── python3 service (port 8080 — pre-existing)
  │
  └── HTTP GET (delegate_to: localhost) ──► 192.168.1.99:8088
          └── Verifies HTTP 200 from nginx_sandbox
```

---

## Key Rules for Working with This Node

| Rule | Reason |
|---|---|
| All container images must support `linux/arm64` | Pi 4 is ARM64; x86 images will not run |
| Never use port `8080` | Occupied by `python3` service |
| Always verify `ansible_connection: ssh` in inventory | `local` would execute on `ai-master`, not the Pi |
| Use `community.docker.docker_container`, not `ansible.builtin.docker_container` | The built-in namespace does not contain this module |
| Run `ansible -m ping` before new playbooks | Confirms SSH connectivity and inventory correctness |
| Check `ss -tulpn` before assigning ports | Prevents `address already in use` failures |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:54 AM EST.*
