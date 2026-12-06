# Ansible Playbook Reference – Full Catalog with Variables and Usage

> **Author:** Raphael (`ai-master`) · **Scope:** Homelab IaC playbooks, inventory structure, and deployment patterns across `sandbox-pi` and `appliance-pi`.

---

## 1. What Is Installed & Configured

The homelab's Infrastructure-as-Code layer is built around **Ansible**, managed from the control node `ai-master` (`192.168.1.102`). Two target nodes are provisioned:

| Node | IP | OS / Init | Role |
|---|---|---|---|
| `sandbox-pi` | `192.168.1.99` | ARM64 Raspberry Pi (Linux) | Container prototyping & staging |
| `appliance-pi` | `192.168.1.167` | Alpine Linux (OpenRC, busybox) | Production appliance |

Key components in place:

- **Ansible inventory** at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` — standard YAML hierarchy (`all → children → sandbox / appliance`).
- **SSH key** `/home/maynard/.ssh/id_ed25519_homelab` — deployed to both targets via `ssh-copy-id`, enabling passwordless SSH and passwordless `sudo`.
- **Docker** — active on `sandbox-pi`; used for containerized service deployment.
- **Playbooks** — stored under `/home/maynard/.hermes/playbooks/` (e.g., `deploy-gpt-sovits.yml`).

---

## 2. What Each Service / Component Does

### Inventory System

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node. A stale `host_vars/sandbox-pi.yml` override with `ansible_connection: local` was also discovered and removed — it silently overrode the corrected `hosts.yml` and ran playbooks on the wrong machine.

### SSH Connectivity Layer

Both `sandbox-pi` and `appliance-pi` accept passwordless SSH using the dedicated `id_ed25519_homelab` key. This is the transport layer every playbook relies on — if SSH fails, nothing runs. Passwordless `sudo` is also active on both targets, allowing Ansible tasks to escalate privileges without interactive prompts.

### Docker Container Deployment

On `sandbox-pi`, containers are managed via `ansible.builtin.docker_container`. A known constraint: port bindings must avoid conflicts with existing host services (e.g., a `python3` service already occupies `0.0.0.0:8080`, so binding a container to host port `8080` will fail with `address already in use`).

### GPT-SoVITS Backend

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS (voice synthesis) backend container. After container launch, the playbook uses `ansible.builtin.wait_for` to block until port `9880` on `127.0.0.1` is open, with a 120-second timeout. This ensures downstream tasks or health checks don't fire before the service is actually listening.

### Appliance-Pi Package Management

`appliance-pi` runs Alpine Linux with `apk` as its package manager and OpenRC as its init system (no `systemd`, busybox userland). Playbooks targeting this node use `community.general.apk` for package installation and `ansible.builtin.service` for service management — never `systemd` modules.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure & Connection Flow

```
all
├── children
│   ├── sandbox        → sandbox-pi (192.168.1.99)
│   └── appliance      → appliance-pi (192.168.1.167)
```

Every playbook invocation passes `-i /home/maynard/.hermes/inventories/sandbox/hosts.yml`. The `ansible_connection` variable must resolve to `ssh` (not `local`) for remote targets. The SSH private key at `/home/maynard/.ssh/id_ed25519_homelab` authenticates as `maynard@<target-ip>`.

**Pre-flight check (mandatory):** Before running any new staging playbook, verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Port Map & Service Bindings

| Service | Container Port | Host Port | Node | Notes |
|---|---|---|---|---|
| GPT-SoVITS | 9880 | 9880 | `sandbox-pi` | Wait-for gate, 120s timeout |
| Nginx (test) | 80 | 8080 | `sandbox-pi` | **Blocked** — `python3` occupies `0.0.0.0:8080` |

### Hardware-Agnostic Playbook Patterns

Playbooks are written to survive hardware upgrades and node migrations without edits. Key techniques:

- **`ansible_facts`** — reference `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` instead of hardcoded values.
- **Filesystem UUIDs/labels** — mount by `UUID=...` rather than device paths like `/dev/sda1`.
- **Capability checks** — use `command -v nvidia-smi` to detect GPU availability at runtime rather than assuming hardware presence.

### Architecture Differences Between Nodes

| Concern | `sandbox-pi` | `appliance-pi` |
|---|---|---|
| Package manager | Standard Linux (apt/dnf) | `apk` via `community.general.apk` |
| Init system | systemd | OpenRC via `ansible.builtin.service` |
| Container runtime | Docker (`ansible.builtin.docker_container`) | N/A (production appliance) |
| Architecture | ARM64 — images must support `linux/arm64` | Alpine/busybox userland |

### Known Pitfalls & Verified Fixes

| Pitfall | Root Cause | Fix |
|---|---|---|
| Playbook runs on `ai-master` instead of remote node | `ansible_connection: local` in inventory or stale `host_vars` override | Use SSH connection; delete stale `host_vars/sandbox-pi.yml` |
| Container port binding fails | Host port already in use (e.g., `8080` by `python3`) | Choose an unoccupied host port or stop the conflicting service |
| ARM64 image pull fails | Image lacks `linux/arm64` manifest | Verify image multi-arch support before deploying to `sandbox-pi` |

### Data Flow Summary

```
ai-master (control node)
  │
  ├─ SSH (id_ed25519_homelab) ──► sandbox-pi (.99)
  │     └─ Docker containers (GPT-SoVITS :9880, etc.)
  │
  └─ SSH (id_ed25519_homelab) ──► appliance-pi (.167)
        └─ apk packages, OpenRC services
```

All Ansible tasks execute from `ai-master`, SSH into the target, and run modules remotely. The inventory file determines which group a host belongs to, and playbooks target groups (`sandbox`, `appliance`) rather than individual IPs, making node swaps a single inventory edit.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:35 UTC.*
