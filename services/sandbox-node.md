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

1. **Install Docker** — `ansible.builtin.package` ensures `docker.io` is present with `update_cache: true`.
2. **Add user to docker group** — `ansible.builtin.user` appends `maynard` to the `docker` group.
3. **Start Docker service** — `ansible.builtin.service` sets `docker` to `started` and `enabled: true` (systemd unit).
4. **Run Nginx container** — `community.docker.docker_container` pulls `nginx:alpine`, maps `8088:80`, and sets `restart_policy: unless-stopped`.
5. **Verify HTTP response** — `ansible.builtin.uri` polls `http://192.168.1.99:8088` from `localhost` (delegated), retrying up to 10 times with a 2-second delay until HTTP 200 is returned.
6. **Report status** — `ansible.builtin.debug` prints the final verification message.

### Inventory & Connection

The inventory file lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. It uses a standard YAML structure (`all → children → sandbox / appliance`) with `ansible_connection: ssh` and the SSH key at `/home/maynard/.ssh/id_ed25519`. An early mistake used `ansible_connection: local`, which would have run tasks on `ai-master` instead of the Pi — this was caught and corrected.

### Data Flow Summary

```
ai-master (Ansible control node)
  │  SSH (ed25519 key)
  ▼
sandbox (192.168.1.99)
  ├── systemd: docker.service (enabled, started)
  ├── group: docker → user maynard
  └── container: nginx_sandbox
        └── 0.0.0.0:8088 → container:80 (nginx:alpine)
```

### Relationship to Other Nodes

The lessons-learned file (`LESSONS.md`) also references `appliance-pi` (`192.168.1.167`), an Alpine Linux node using `apk` + OpenRC (no systemd). The sandbox is where patterns are tested first; appliance-pi receives hardened, proven deployments. Both nodes share the same Ansible inventory structure but differ in package managers and init systems.

---

## Key Lessons & Gotchas

- **ARM64 image compatibility** — Always verify `linux/arm64` support before pulling images. The Pi 4 cannot run `amd64`-only images.
- **Port conflicts** — Port `8080` is occupied by a `python3` process on the sandbox. Always check `ss -tlnp` before assigning host ports.
- **SSH vs. local connection** — Inventory must specify `ansible_connection: ssh` for remote nodes. Using `local` silently executes on the control node.
- **Hardware inventory is declarative** — `~/homelab-iac/hardware/<node>.yaml` is the sole source of truth for hardware specs. Keep `profile_infra.yaml` for roles and intended services only.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The sandbox is provisioned entirely through Ansible playbooks and YAML inventories — no manual SSH configuration. |
| **SSH** | Secure Shell | The protocol used by `ai-master` to remotely manage the sandbox over the LAN. |
| **YAML** | Yet Another Markup Language | The format for Ansible playbooks, inventories, and hardware inventory files. |
| **eMMC** | embedded MultiMediaCard | The 7.4 GB onboard flash storage on the Raspberry Pi 4. |
| **NUMA** | Non-Uniform Memory Access | The Pi 4's CPU topology exposes two NUMA nodes; relevant for performance tuning. |
| **MAC** | Media Access Control | Unique hardware address for each network interface (`eth0`, `wlan0`). |
| **TLA** | Three-Letter Acronym | This glossary section itself — a convention for demystifying jargon. |
| **HTTP** | HyperText Transfer Protocol | The protocol used to verify the Nginx container responds with status 200. |
| **RAG** | Retrieval-Augmented Generation | The homelab's knowledge pipeline; lessons learned on the sandbox feed into RAG sync. |
| **KV** | Key-Value | Refers to key-value pair storage patterns used in inventory and configuration files. |
| **PXE** | Preboot Execution Environment | Not used on sandbox, but relevant to other homelab nodes for network booting. |
| **OOM** | Out of Memory | A risk on the Pi 4's limited RAM; compressed swap (`zram0`) helps mitigate it. |
| **TTL** | Time to Live | DNS/cache expiry concept; also applies to container restart policies and retry logic. |
| **AST** | Abstract Syntax Tree | Used internally by Ansible to parse playbooks before execution. |
| **MoE** | Mixture of Experts | An AI model architecture

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:16 PM EST.*
