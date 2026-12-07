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

The full deployment is codified in a single Ansible playbook (`sandbox_nginx.yml`) that runs against the `sandbox` host group with `become: true`. Here is the task flow:

| # | Task | Module | What It Does |
|---|---|---|---|
| 1 | Ensure Docker is installed | `ansible.builtin.package` | Installs `docker.io` with `update_cache: true` |
| 2 | Add user to docker group | `ansible.builtin.user` | Adds `maynard` to the `docker` group (`append: true`) |
| 3 | Start Docker service | `ansible.builtin.service` | Starts and enables the `docker` systemd unit |
| 4 | Run Nginx container | `community.docker.docker_container` | Pulls `nginx:alpine`, starts it with port mapping `8088:80`, sets `restart_policy: unless-stopped` |
| 5 | Wait for Nginx to respond | `ansible.builtin.uri` | HTTP GET to `http://192.168.1.99:8088`, expects status `200`, retries up to 10 times with 2-second delay |
| 6 | Report status | `ansible.builtin.debug` | Prints the verified HTTP status code |

**Important detail on Task 5:** The HTTP check uses `delegate_to: localhost` with `become: false`. This means the verification request originates from `ai-master` (the control node), not from the sandbox itself. This validates **end-to-end LAN reachability** — confirming that the container is not just running locally but is actually accessible across the network.

### Module Correctness Lessons

Two module-level mistakes were caught and corrected during sandbox bring-up:

1. **`ansible.builtin.docker_container` does not exist.** The correct fully-qualified collection name is `community.docker.docker_container`. Using the `ansible.builtin` namespace would fail at parse time.
2. **Docker port mappings must use `HOST:CONTAINER` format.** The playbook correctly specifies `"{{ host_port }}:{{ container_port }}"` (i.e., `8088:80`), not the reverse.

### Port Reservation Discipline

Before assigning any new port on `192.168.1.99`, the established practice is to run `ss -tulpn` on the node to check for existing listeners. Port `8080` is permanently reserved on this node due to the `python3` service. The lessons-learned log codifies this as a standing rule.

### `host_vars` Precedence

A leftover `host_vars` file in the sandbox inventory directory once caused variable precedence conflicts. The lesson: always audit the full inventory directory tree (`hosts.yml`, `group_vars/`, `host_vars/`) when modifying connection settings, because `host_vars` values override inventory-level definitions.

---

## Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       │
  │       ├── docker.io (systemd, enabled on boot)
  │       │       └── nginx_sandbox container
  │       │             └── listens on 0.0.0.0:8088 → container:80
  │       │
  │       └── python3 service (pre-existing, binds 0.0.0.0:8080)
  │
  └── HTTP GET (delegate_to: localhost) ──► 192.168.1.99:8088
          └── Verifies HTTP 200 from nginx_sandbox
```

---

## Key Takeaways

- **ARM64 only:** Every image must have an `linux/arm64` manifest.
- **Never use port 8080** on this node — it is occupied by a `python3` service.
- **Use `community.docker.docker_container`**, not `ansible.builtin.docker_container`.
- **Always verify SSH connectivity** (`ansible -m ping`) before running playbooks.
- **HTTP checks are delegated to `ai-master`** to prove LAN-level reachability, not just local container health.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:26 PM EST.*
