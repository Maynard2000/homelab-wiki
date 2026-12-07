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

The deployment playbook lives in the homelab IaC repo and executes against the `sandbox` host group. Here is the full task flow:

| # | Task | Module | Purpose |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with `update_cache: true` |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to `docker` group (`append: true`) |
| 3 | Start Docker service | `ansible.builtin.service` | Ensures `docker` is `started` and `enabled` (survives reboot) |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, starts it with port mapping `8088:80`, restart policy `unless-stopped` |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | HTTP GET to `http://192.168.1.99:8088`, expects status `200`, retries up to 10 times with 2-second delays |
| 6 | Report status | `ansible.builtin.debug` | Prints verification message with host, port, and HTTP status |

**Important implementation details:**

- The playbook uses `community.docker.docker_container`, **not** `ansible.builtin.docker_container` (which does not exist — a lesson learned the hard way).
- The HTTP verification task uses `delegate_to: localhost` with `become: false`, meaning the health check runs **from `ai-master`**, not from the Pi itself. This validates end-to-end LAN reachability rather than just a local loopback check.
- Port mappings follow the `HOST:CONTAINER` format (`"8088:80"`).
- The playbook runs with `become: true` (root privileges) and `gather_facts: false` for speed.

### Data Flow Diagram

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       │
  │       ├── docker.io (systemd service, port 2376/2375 internal)
  │       │       └── nginx_sandbox container
  │       │               └── binds 0.0.0.0:8088 → container:80
  │       │
  │       └── python3 service (pre-existing, binds 0.0.0.0:8080)
  │
  └── HTTP check (delegate_to: localhost) ──► http://192.168.1.99:8088
```

### Port Reservation Rules

| Port | Status on `sandbox-pi` | Reason |
|---|---|---|
| `8080` | **Reserved — do not use** | Existing `python3` service binds `0.0.0.0:8080` |
| `8088` | Available, used by `nginx_sandbox` | Safe alternative chosen after `8080` conflict |

Before assigning new ports, always run `ss -tulpn` on the node to check for existing listeners.

---

## Lessons Learned & Operational Rules

These are drawn directly from the engineering log in `homelab-iac/docs/LESSONS.md`:

1. **ARM64 image check:** Every container image must support `linux/arm64`. Verify before pulling.
2. **Inventory connection:** Always confirm `ansible_connection: ssh` — never `local` — before running playbooks against `192.168.1.99`.
3. **Module correctness:** Use `community.docker.docker_container`, not `ansible.builtin.docker_container`.
4. **Port hygiene:** Check `ss -tulpn` before assigning sandbox ports. Port `8080` is permanently reserved.
5. **Remote verification:** Delegate HTTP health checks to `localhost` (`ai-master`) to validate real LAN reachability.
6. **Host vars precedence:** Watch for leftover `host_vars/` files that can override inventory settings and cause unexpected behavior.
7. **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) and filesystem UUIDs/labels rather than hardcoded paths or interface names, so playbooks survive hardware upgrades and node migrations.

---

## Relationship to Other Nodes

| Node | Role | Key Difference |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | Container prototyping & staging | ARM64, systemd, Docker |
| `appliance-pi` (`192.168.1.167`) | Production workloads | Alpine Linux, OpenRC (no systemd), `apk` package manager, busybox userland |

The sandbox is where you **break things safely**. Once a container configuration is validated on `sandbox-pi`, it can be adapted for `appliance-pi` — keeping in mind that `appliance-pi` uses `community.general.apk` for packages and `ansible.builtin.service` with OpenRC instead of systemd.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:16 PM EST.*
