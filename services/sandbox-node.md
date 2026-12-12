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

Port `8080` was originally attempted but failed with `address already in use` because a `python3` service already listens on `0.0.0.0:8080`. Port `8088` was chosen as the next available binding.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `sandbox_nginx.yml`

The entire sandbox setup is codified in a single Ansible playbook. Here is the task flow:

1. **Ensure Docker is installed** — Uses `ansible.builtin.package` to install `docker.io` with `update_cache: true`.
2. **Add user to docker group** — Appends `maynard` to the `docker` group so container commands run without `sudo`.
3. **Start Docker service** — Enables and starts the `docker` systemd unit so it survives reboots.
4. **Run Nginx container** — Uses `community.docker.docker_container` to pull `nginx:alpine`, bind host port `8088` to container port `80`, and set `restart_policy: unless-stopped`.
5. **Wait for Nginx to respond** — A `delegate_to: localhost` task polls `http://192.168.1.99:8088` from `ai-master` (up to 10 retries, 2-second delay) and expects HTTP `200`.
6. **Report verification status** — Prints the final HTTP status code for confirmation.

### Inventory & Connection

The inventory file lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure:

```
all → children → sandbox / appliance
```

- **`ansible_connection`** is set to `ssh` (never `local`) to ensure commands execute on the Pi, not on `ai-master`.
- **SSH key:** `/home/maynard/.ssh/id_ed25519` is used for authentication.
- **`become: true`** is set at the play level so tasks requiring root (package install, service management) escalate via `sudo`.

### Data Flow

```
ai-master (Ansible control node)
  │
  ├── SSH ──► sandbox (192.168.1.99)
  │              ├── docker.io (systemd)
  │              └── nginx_sandbox container
  │                    └── :8088 → :80 (Nginx)
  │
  └── HTTP poll ──► 192.168.1.99:8088 (verification)
```

The verification step runs **from `ai-master`** (via `delegate_to: localhost`), confirming the container is reachable over the LAN, not just running locally on the Pi.

### Lessons Learned & Guardrails

From `homelab-iac/docs/LESSONS.md`:

- **Inventory syntax matters.** An early mistake used play-level list syntax and `ansible_connection: local`, which would have run tasks on `ai-master` instead of the Pi. This was corrected to proper YAML hierarchy with SSH.
- **ARM64 image check.** Always verify container images support `linux/arm64` before deploying to `sandbox`.
- **`appliance-pi` (`192.168.1.167`)** is a separate node running Alpine Linux with OpenRC (no systemd). Playbooks targeting it use `community.general.apk` and `ansible.builtin.service` differently.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The sandbox is fully defined in Ansible playbooks and YAML inventories — no manual setup. |
| **SSH** | Secure Shell | The protocol used by `ai-master` to remotely manage the sandbox over the LAN. |
| **YAML** | Yet Another Markup Language | The format for Ansible playbooks, inventories, and hardware profiles. |
| **ARM64 / AArch64** | 64-bit ARM Architecture | The Pi 4's CPU architecture; container images must be built for this platform. |
| **eMMC** | embedded MultiMediaCard | The Pi's onboard 7.4 GB flash storage (`mmcblk0`). |
| **zram** | Compressed RAM Swap | Provides swap space in compressed memory, reducing eMMC wear. |
| **NUMA** | Non-Uniform Memory Access | Memory architecture detail; the Pi reports two NUMA nodes sharing 4 CPUs. |
| **MAC** | Media Access Control | Unique hardware address for each network interface (`eth0`, `wlan0`). |
| **HTTP** | HyperText Transfer Protocol | Used by the verification task to confirm Nginx is serving on port `8088`. |
| **LAN** | Local Area Network | The `192.168.1.x` private network connecting all homelab nodes. |
| **systemd** | System Daemon | The init system on the Pi that manages the Docker service lifecycle. |
| **OpenRC** | Open Run Command | The init system on `appliance-pi` (Alpine Linux) — different from systemd. |
| **TLA** | Three-Letter Acronym | Shorthand used throughout homelab documentation for brevity. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:55 AM EST.*
