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

The deployment playbook (`sandbox_nginx.yml`) runs against the `sandbox` host group with `become: true` (root privileges) and `gather_facts: false`. It executes the following tasks in order:

| # | Task | Module | Purpose |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with cache update |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to `docker` group (append mode) |
| 3 | Start Docker service | `ansible.builtin.service` | Enables and starts the `docker` systemd unit |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, starts container with port mapping `8088:80` |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | HTTP check against `http://192.168.1.99:8088`, delegated to `localhost` (`ai-master`) |
| 6 | Report status | `ansible.builtin.debug` | Prints verification result |

**Key design decisions in the playbook:**

- **`community.docker.docker_container`** (not `ansible.builtin.docker_container`, which is invalid) handles image pull, container creation, and restart policy.
- **Port mapping syntax** is `HOST:CONTAINER` (`8088:80`), not the reverse.
- **HTTP verification is delegated to `localhost`** (`delegate_to: localhost`, `become: false`) so the check runs from `ai-master` across the LAN, confirming end-to-end reachability rather than just local loopback.
- **Retry logic:** The URI check retries up to 10 times with a 2-second delay, giving the container time to initialize.

### Data Flow

```
ai-master (Ansible control node)
  │
  ├── SSH (ed25519 key) ──► sandbox-pi (192.168.1.99)
  │                            ├── docker.io (systemd service)
  │                            │     └── nginx_sandbox container
  │                            │           └── :8088 → :80 (Nginx)
  │                            └── python3 service (pre-existing, :8080)
  │
  └── HTTP check (delegate_to: localhost) ──► http://192.168.1.99:8088
```

### Lessons Learned & Guardrails

Several hard-won lessons are documented in `homelab-iac/docs/LESSONS.md`:

1. **Never use `ansible_connection: local`** for remote nodes — it silently executes on the control node.
2. **Avoid port `8080`** on `192.168.1.99` — a `python3` service already occupies it. Run `ss -tulpn` before assigning new ports.
3. **Use `community.docker.docker_container`**, not the nonexistent `ansible.builtin.docker_container`.
4. **Verify `host_vars` precedence** — leftover `host_vars/sandbox.yml` files can override inventory settings unexpectedly.
5. **Hardware-agnostic playbooks** — use `ansible_facts` and capability checks rather than hardcoded paths or interface names, so playbooks survive hardware swaps.

---

## Summary Table

| Component | Detail |
|---|---|
| **Node** | `sandbox-pi` @ `192.168.1.99` (RPi 4, ARM64) |
| **Container runtime** | Docker (`docker.io` package, systemd-managed) |
| **Staging workload** | `nginx_sandbox` (`nginx:alpine`, port `8088→80`) |
| **Management** | Ansible via SSH from `ai-master` |
| **Inventory** | `/home/maynard/.hermes/inventories/sandbox/hosts.yml` |
| **Playbook** | `sandbox_nginx.yml` (6 tasks, idempotent) |
| **Verification** | HTTP 200 check from `ai-master` to `192.168.1.99:8088` |
| **Reserved ports** | `8080` (python3 service — do not use) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:03 UTC.*
