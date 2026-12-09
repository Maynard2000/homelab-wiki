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

Port `8080` was originally attempted but **rejected** because a `python3` service already listens on `0.0.0.0:8080` on this node. Port `8088` was chosen instead after confirming it was free.

---

## How It Is Deployed & Wired Together

### Ansible Inventory

The node is defined in `/home/maynard/.hermes/inventories/sandbox/hosts.yml` using a standard YAML structure:

```
all → children → sandbox / appliance
```

- **Connection:** SSH (never `local`) using key `/home/maynard/.ssh/id_ed25519_homelab`
- **Pre-flight check:** Always run `ansible -i .../hosts.yml sandbox -m ping` before executing new playbooks to confirm SSH reachability.

### Playbook: `sandbox_nginx.yml`

The deployment playbook runs against the `sandbox` host group with `become: true` (root privileges). Here is the task flow:

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present with cache update.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` enables and starts the `docker` systemd unit.
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, starts it with port mapping `8088:80`, and sets restart policy to `unless-stopped`.
5. **Verify Nginx** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` from `localhost` (delegated), retrying up to 10 times with a 2-second delay, expecting HTTP 200.
6. **Report status** — `ansible.builtin.debug` outputs the final verification result.

### Data Flow Summary

```
ai-master (Ansible controller)
  │
  ├─ SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                │
  │                                ├─ systemd: docker.service (enabled, started)
  │                                ├─ docker group: maynard
  │                                └─ container: nginx_sandbox
  │                                     └─ 0.0.0.0:8088 → 80/tcp (nginx:alpine)
  │
  └─ HTTP probe (localhost) ──► 192.168.1.99:8088 (verification)
```

### Lessons Learned & Guardrails

- **Inventory syntax matters:** An earlier version used play-level list syntax and `ansible_connection: local`, which would have executed tasks locally on `ai-master` instead of SSH-ing to the Pi. This was corrected to standard group-based YAML with explicit SSH.
- **Port conflicts:** Port `8080` is occupied by a `python3` service on `sandbox-pi`. Always verify port availability before assigning container bindings.
- **ARM64 image requirement:** All container images must have `linux/arm64` manifests. The `nginx:alpine` image satisfies this; always check before deploying new workloads.
- **`appliance-pi` contrast:** The production node (`appliance-pi` at `192.168.1.167`) runs Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Playbooks targeting it must use `community.general.apk` and `ansible.builtin.service` with OpenRC semantics — never assume `systemd` availability.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:09 AM EST.*
