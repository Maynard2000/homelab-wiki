# Sandbox Node — Deep Dive

## Overview

The **Sandbox Node** (`sandbox-pi`) is a Raspberry Pi 4 Model B serving as the homelab's container prototyping and staging environment. It sits at `192.168.1.99` on the LAN and is managed remotely via Ansible over SSH from `ai-master`. Its role is to let you test container images, port bindings, and deployment patterns before promoting anything to production nodes like `appliance-pi`.

---

## Hardware Profile

| Attribute | Value |
|---|---|
| **Node** | `sandbox-pi` (`192.168.1.99`) |
| **Model** | Raspberry Pi 4 Model B Rev 1.5 |
| **Architecture** | `aarch64` (ARM64) |
| **CPU** | Cortex-A72, 4 cores, 1800 MHz |
| **Storage** | `mmcblk0` (7.4 GB eMMC), `zram0` (compressed swap) |
| **Network (wired)** | `eth0` — up, 1000 Mb/s, MAC `e4:5f:01:9c:47:6f` |
| **Network (wireless)** | `wlan0` — down, MAC `e4:5f:01:9c:47:70` |
| **GPU / PCI** | None detected |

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

Port `8080` was originally attempted but failed with `address already in use` because a `python3` service already listens on `0.0.0.0:8080`. Port `8088` was chosen instead and verified working.

### 3. Reset Sandbox Tool

A dedicated tool (`reset_sandbox.py`) provides a verified, immutable-overlayroot reset workflow. It is gated behind the mutating-tools confirmation system so it cannot fire accidentally.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `sandbox_nginx.yml`

The playbook targets the `sandbox` host group and runs with `become: true` (root). It executes these tasks in order:

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to `docker`.
3. **Start Docker service** — `ansible.builtin.service` starts and enables `docker`.
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, binds `8088:80`, sets restart policy `unless-stopped`.
5. **Verify HTTP 200** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` (delegated to localhost) up to 10 retries with 2-second delays.
6. **Report status** — Debug message confirms the container is reachable.

### Inventory & SSH

- **Inventory file:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml`
- **SSH key:** `/home/maynard/.ssh/id_ed25519_homelab`
- **Structure:** Standard YAML `all → children → sandbox / appliance` with `ansible_connection: ssh` (not `local`).
- **Pre-flight check:** Always run `ansible -i .../hosts.yml sandbox -m ping` before executing new staging playbooks.

### Reset Sandbox Workflow (`reset_sandbox.py`)

The reset tool performs a three-step verified reboot:

1. **Capture boot timestamp** — SSHes to `192.168.1.99` and runs `uptime -s` to record the pre-reset boot time.
2. **Reboot via Ansible** — Invokes an Ansible reboot command using the `homelab-iac/inventory.ini` inventory file.
3. **Verify boot timestamp changed** — After the node comes back, it re-checks `uptime -s` and confirms the timestamp differs from the pre-reset value, proving the node truly rebooted.

The tool reads node details from the homelab-iac inventory, locates the sandbox node by hostname, and uses the node's IP for direct SSH verification. It is registered in the mutating-tools confirmation gate, meaning it requires explicit approval before execution.

---

## Data Flow Summary

```
ai-master
  │
  ├── Ansible (SSH, key: id_ed25519_homelab)
  │     └── sandbox_nginx.yml ──► sandbox-pi (192.168.1.99)
  │           ├── installs docker.io
  │           ├── deploys nginx_sandbox container
  │           └── binds 8088 → 80
  │
  └── reset_sandbox.py
        ├── SSH: uptime -s (before)
        ├── Ansible reboot via homelab-iac/inventory.ini
        └── SSH: uptime -s (after, verify changed)
```

---

## Lessons Learned (from `LESSONS.md`)

- **Port conflict:** Port `8080` is occupied by a `python3` service on `sandbox-pi`. Always check `ss -tlnp` before assigning container host ports.
- **Inventory syntax:** Early attempts used play-level list syntax with `ansible_connection: local`, which risked running tasks locally on `ai-master` instead of SSHing to the Pi. Fixed by converting to standard YAML group structure with explicit SSH.
- **ARM64 images only:** All container images must have `linux/arm64` manifests. This is non-negotiable on this hardware.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:42 AM EST.*
