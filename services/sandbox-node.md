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

Port `8080` was originally attempted but failed with `address already in use` because an existing `python3` service already listens on `0.0.0.0:8080` on this node. Port `8088` was chosen as the working alternative.

---

## How It Is Deployed & Wired Together

### Ansible Inventory

The node is defined in `/home/maynard/.hermes/inventories/sandbox/hosts.yml` using a standard YAML structure (`all → children → sandbox / appliance`). SSH connectivity uses the key `/home/maynard/.ssh/id_ed25519_homelab`. An earlier version used `ansible_connection: local`, which risked executing playbooks on `ai-master` instead of reaching the Pi over the network. This was corrected and is now a standing rule: always verify SSH connectivity before running playbooks.

**Verified pre-flight command:**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Playbook: `sandbox_nginx.yml`

The deployment playbook runs against the `sandbox` host group with `become: true` (root privileges). Here is the task sequence:

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present with `update_cache: true`.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` sets `docker` to `started` and `enabled: true` (systemd on Raspberry Pi OS).
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, starts it with port mapping `8088:80`, and sets `restart_policy: unless-stopped`.
5. **Verify Nginx** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` from `localhost` (delegated), retrying up to 10 times with a 2-second delay, expecting HTTP 200.
6. **Report status** — `ansible.builtin.debug` outputs the final verification result.

### Data Flow Summary

```
ai-master (Ansible controller)
  │  SSH (id_ed25519_homelab)
  ▼
sandbox-pi (192.168.1.99)
  ├── systemd: docker.service (enabled, started)
  ├── user: maynard ∈ docker group
  └── container: nginx_sandbox
        └── nginx:alpine → host 8088 → container 80
```

### Key Lessons Encoded

- **Port conflicts matter.** Always check for existing listeners before binding a host port. The `python3` service on `8080` is a known occupant.
- **ARM64 image compatibility.** Every image must be multi-arch or explicitly built for `linux/arm64`.
- **Inventory integrity.** Never use `ansible_connection: local` for remote nodes — always SSH.
- **Pre-flight ping.** Run the ping module against the target group before any staging playbook to confirm reachability.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:22 AM EST.*
