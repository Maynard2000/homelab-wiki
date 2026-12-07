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

The deployment playbook runs against the `sandbox` host group with `become: true` (root privileges). Here is the task flow:

| # | Task | Module | Purpose |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with `update_cache: true` |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to `docker` group (`append: true`) |
| 3 | Start Docker service | `ansible.builtin.service` | Enables and starts the `docker` systemd unit |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, starts it with port mapping `8088:80`, restart policy `unless-stopped` |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | HTTP GET to `http://192.168.1.99:8088`, expects status `200`, retries up to 10 times with 2-second delay |
| 6 | Report status | `ansible.builtin.debug` | Prints verification result |

**Important detail on Task 5:** The HTTP check uses `delegate_to: localhost` with `become: false`. This means the health check fires from `ai-master` (the control node) over the LAN, not from the Pi itself. This verifies **end-to-end network reachability** — confirming that the container is actually accessible from other machines on the network, not just locally.

### Module Gotchas Discovered

Two Ansible module mistakes were caught and corrected during sandbox bring-up:

1. **`ansible.builtin.docker_container` does not exist.** The correct fully-qualified collection name is `community.docker.docker_container`. Using the `builtin` namespace would fail at parse time.
2. **Docker port mappings must use `HOST:CONTAINER` syntax** (e.g., `"8088:80"`), not `CONTAINER:HOST`.

### Port Reservation Rules

Before assigning any new container port on `sandbox-pi`, run `ss -tulpn` to check for conflicts. The lessons-learned log records that port `8080` is permanently reserved by a `python3` service on this node. Port `8088` is the designated sandbox staging port.

---

## Data Flow Summary

```
ai-master (control node)
  │
  ├─ SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                ├─ docker.io (systemd)
  │                                ├─ nginx_sandbox container
  │                                │    └─ 0.0.0.0:8088 → container:80
  │                                └─ python3 service on :8080 (pre-existing)
  │
  └─ HTTP check (delegate_to: localhost) ──► 192.168.1.99:8088
                                              (verifies LAN reachability)
```

---

## Lessons Learned & Operational Rules

| Rule | Detail |
|---|---|
| **ARM64 only** | Every container image must support `linux/arm64`. |
| **Never use `ansible_connection: local`** | Always SSH to `.99`; verify inventory before running playbooks. |
| **Avoid port 8080** | Reserved by `python3` on `sandbox-pi`. Use `8088` for staging. |
| **Use `community.docker.docker_container`** | Not `ansible.builtin.docker_container`. |
| **Check ports first** | Run `ss -tulpn` before assigning new host ports. |
| **Verify from control node** | Delegate HTTP checks to `localhost` (`ai-master`) to confirm LAN reachability. |
| **Hardware-agnostic playbooks** | Use `ansible_facts` and capability checks rather than hardcoded device paths or interface names, so playbooks survive hardware changes. |
| **`host_vars` precedence** | Leftover `host_vars` files can override inventory settings — clean them up when restructuring inventories. |

---

## Relationship to Production

The sandbox is intentionally lightweight — a single test container on a single port. Its purpose is to validate that a container image, port mapping, and Ansible task pattern work correctly on ARM64 hardware before those changes are promoted to `appliance-pi` (`192.168.1.167`), which runs Alpine Linux with OpenRC (no systemd) and uses `apk` for package management. The playbook patterns, port conventions, and verification steps proven on the sandbox become the template for production deployments.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:19 AM EST.*
