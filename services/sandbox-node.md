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

The deployment playbook lives in the homelab IaC repo and targets `hosts: sandbox` with `become: true`. Here is the full task flow:

| # | Task | Module | Purpose |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with `update_cache: true` |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to `docker` group (`append: true`) |
| 3 | Start Docker service | `ansible.builtin.service` | Enables and starts the `docker` systemd unit |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, maps `8088:80`, sets `restart_policy: unless-stopped` |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | HTTP GET to `http://192.168.1.99:8088`, retries 10× with 2s delay |
| 6 | Report status | `ansible.builtin.debug` | Prints verification result |

**Important module note:** The container task uses `community.docker.docker_container`, **not** `ansible.builtin.docker_container` (which does not exist). This was a documented mistake corrected during the initial sandbox build-out.

### Verification Flow

The HTTP check in task 5 uses `delegate_to: localhost` and `become: false`. This means the `uri` module runs **on `ai-master`**, not on the Pi itself. This is intentional — it verifies end-to-end LAN reachability from the control node to the sandbox, confirming that the container is actually accessible over the network and not just bound locally.

### Port Reservation Rules

| Port | Status on `sandbox-pi` | Reason |
|---|---|---|
| `8080` | **Reserved — do not use** | Existing `python3` service binds `0.0.0.0:8080` |
| `8088` | Available — used by `nginx_sandbox` | Safe alternative discovered after `8080` conflict |

Always run `ss -tulpn` on the sandbox before assigning new ports to containers.

---

## Lessons Learned & Operational Rules

The following rules are codified in `homelab-iac/docs/LESSONS.md` and must be followed for any future sandbox work:

1. **ARM64 image check:** Every container image must support `linux/arm64`. Verify before pulling.
2. **Inventory connection:** Always confirm `ansible_connection: ssh` — never `local` — before running playbooks against `192.168.1.99`.
3. **Module correctness:** Use `community.docker.docker_container` for container management. The `ansible.builtin` variant does not exist.
4. **Port mapping syntax:** Docker port mappings must follow `HOST:CONTAINER` format (e.g., `8088:80`).
5. **Port conflicts:** Check `ss -tulpn` before assigning sandbox ports. Port `8080` is permanently reserved.
6. **Remote verification:** Delegate HTTP checks to `localhost` (`ai-master`) via `delegate_to: localhost` to validate LAN reachability.
7. **`host_vars` precedence:** A leftover `host_vars/` file can override inventory settings. Clean up stale variable files when restructuring inventories.

---

## Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                    │
  │                                    ├── docker.io (systemd, enabled)
  │                                    │     └── nginx_sandbox container
  │                                    │           └── 8088:80 (nginx:alpine)
  │                                    │
  │                                    └── python3 service (port 8080, pre-existing)
  │
  └── HTTP check (delegate_to: localhost) ──► http://192.168.1.99:8088
                                               (verifies end-to-end reachability)
```

The sandbox is intentionally minimal — one container, one port, one playbook — making it the ideal place to validate new deployment patterns before they touch production infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:05 PM EST.*
