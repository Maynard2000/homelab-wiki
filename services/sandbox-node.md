# Sandbox Node — Deep Dive

## Overview

The **Sandbox Node** (`sandbox`) is a Raspberry Pi 4 Model B serving as the homelab's container prototyping and staging environment. It sits at `192.168.1.99` on the LAN and is managed remotely via Ansible over SSH from `ai-master`. Its role is to let you test container images, port bindings, and deployment patterns before promoting anything to production nodes.

---

## Hardware Profile

| Attribute | Value |
|---|---|
| **Node** | `sandbox` (`192.168.1.99`) |
| **Model** | Raspberry Pi 4 Model B Rev 1.5 |
| **Architecture** | `aarch64` (ARM64) |
| **CPU** | Cortex-A72, 4 cores, 1800 MHz |
| **Storage** | `mmcblk0` (7.4 GB eMMC), `zram0` (compressed swap) |
| **Network (wired)** | `eth0` — up, 1000 Mb/s, MAC `e4:5f:01:9c:47:6f` |
| **Network (wireless)** | `wlan0` — down, MAC `e4:5f:01:9c:47:70` |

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

Port `8080` was originally attempted but failed with `address already in use` because a `python3` service already listens on `0.0.0.0:8080`. Port `8088` was chosen as the next available port.

---

## How It Is Deployed & Wired Together

### Ansible Inventory & SSH

The sandbox is managed through two inventory sources:

- **Canonical inventory:** `homelab-iac/inventory.ini` — used by the `reset_sandbox` tool and general IaC operations.
- **Hermes inventory:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml` — uses standard YAML `all → children → sandbox / appliance` structure with SSH via `/home/maynard/.ssh/id_ed25519_homelab`.

> **Lesson learned:** An earlier version of the Hermes inventory used play-level list syntax and `ansible_connection: local`, which risked executing tasks locally on `ai-master` instead of SSH-ing to `.99`. This was corrected. Always verify connectivity with `ansible -i ... sandbox -m ping` before running new playbooks.

### Playbook: `sandbox_nginx.yml`

The deployment playbook runs against the `sandbox` host group with `become: true` and executes these tasks in order:

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` enables and starts the `docker` systemd unit.
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine` and binds host port `8088` to container port `80` with `unless-stopped` restart policy.
5. **Verify Nginx** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` from `localhost` (delegated), retrying up to 10 times with a 2-second delay until HTTP 200 is returned.
6. **Report status** — `ansible.builtin.debug` outputs the verification result.

### Reset Tool: `reset_sandbox.py`

A dedicated tool (`lab-runner/tools/reset_sandbox.py`) provides a verified sandbox reset workflow:

- **Boot timestamp check:** SSHes to the sandbox and runs `uptime -s` to record the boot time before reset.
- **Reboot via Ansible:** Invokes Ansible using `homelab-iac/inventory.ini` to trigger a node reboot.
- **Boot timestamp verification:** After reboot, confirms the boot timestamp changed, proving the reset actually occurred.
- **Confirmation gate:** The tool is registered in the mutating-tools confirmation gate, requiring explicit approval before execution.

### Data Flow Summary

```
ai-master
  │
  ├── Ansible (SSH, key: id_ed25519_homelab)
  │     └── sandbox_nginx.yml ──► sandbox (192.168.1.99)
  │           ├── docker.io installed
  │           ├── nginx_sandbox container started
  │           └── port 8088 → 80 verified
  │
  └── reset_sandbox.py
        ├── SSH uptime -s (before)
        ├── Ansible reboot via inventory.ini
        └── SSH uptime -s (after, verify change)
```

### Key Ports on Sandbox

- **8088/tcp** — Nginx container (staging workload)
- **8080/tcp** — Reserved by existing `python3` service (do not bind containers here)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:12 PM EST.*
