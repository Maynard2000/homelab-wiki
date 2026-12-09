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

The node is defined in `/home/maynard/.hermes/inventories/sandbox/hosts.yml` using a standard YAML structure (`all → children → sandbox / appliance`). SSH connectivity uses the key `/home/maynard/.ssh/id_ed25519_homelab`. An earlier version used `ansible_connection: local`, which risked executing playbooks locally on `ai-master` instead of reaching the Pi over the network — this was corrected and is now a documented lesson.

**Pre-flight check pattern:**

```
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run this before executing any new staging playbook.

### Playbook: `sandbox_nginx.yml`

The deployment playbook runs against the `sandbox` host group with `become: true` (root privileges). It executes these tasks in order:

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present with cache update.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` sets `docker` to `started` and `enabled: true` (systemd unit).
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, binds `8088:80`, and sets restart policy to `unless-stopped`.
5. **Verify Nginx** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` (delegated to localhost) up to 10 retries with 2-second delays, expecting HTTP 200.
6. **Report status** — `ansible.builtin.debug` outputs the final verification result.

### Data Flow

```
ai-master ──SSH──▶ sandbox-pi (192.168.1.99)
                        │
                        ├── systemd: docker.service (boot-enabled)
                        │
                        └── Docker Engine
                              └── nginx_sandbox container
                                    ├── listens on container port 80
                                    └── mapped to host port 8088
                                          │
                                          ▼
                              LAN clients → 192.168.1.99:8088
```

### Key Lessons Encoded

- **Port conflicts:** Always check for existing listeners before binding host ports. Port `8080` is occupied by a `python3` service on this node.
- **ARM64 images only:** Verify `linux/arm64` support before pulling any image.
- **SSH not local:** Inventory must use SSH connection to `192.168.1.99`, never `ansible_connection: local`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:15 AM EST.*
