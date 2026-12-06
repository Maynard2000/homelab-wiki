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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS text-to-speech backend. After container launch, it uses `ansible.builtin.wait_for` to confirm the service is listening on `127.0.0.1:9880` with a 120-second timeout — a readiness gate that prevents downstream tasks from firing before the backend is actually available.

### Hardware-Agnostic Playbook Design

Playbooks are written to survive hardware upgrades, drive swaps, and node migrations without edits. They rely on:

- **Ansible facts** (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) for runtime hardware discovery.
- **Filesystem UUIDs/labels** (`UUID=...`) instead of device paths like `/dev/sda1`.
- **Capability checks** (`command -v nvidia-smi`) to conditionally enable GPU-dependent tasks.

A `hardware_inventory` and `discover_nodes` mechanism serves as the sole source of truth for live hardware specs, keeping playbooks decoupled from physical topology.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
├── children
│   ├── sandbox        → sandbox-pi (192.168.1.99)
│   └── appliance      → appliance-pi (192.168.1.167)
```

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. Every playbook invocation must pass `-i` pointing to this file. The `ansible_connection` variable is set to `ssh` (never `local`) for both targets.

### Pre-Flight Verification

Before any new playbook run, the canonical verification command is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability, key authentication, and Python availability on the target. If this fails, the playbook will not run.

### Playbook Execution Flow

| Step | Mechanism | Detail |
|---|---|---|
| 1. Inventory load | `-i hosts.yml` | Groups `sandbox` / `appliance` resolved |
| 2. SSH transport | `id_ed25519_homelab` | Passwordless key auth to target |
| 3. Privilege escalation | `become: true` | Passwordless `sudo` on target |
| 4. Package management | `community.general.apk` (Alpine) / `apt` (ARM64 Linux) | Node-specific package manager |
| 5. Service management | `ansible.builtin.service` | OpenRC on `appliance-pi`; systemd on `sandbox-pi` |
| 6. Container deploy | `ansible.builtin.docker_container` | `sandbox-pi` only; ARM64 images required |
| 7. Readiness gate | `ansible.builtin.wait_for` | Port-based health check (e.g., `9880` for GPT-SoVITS) |

### Platform-Specific Constraints

| Constraint | Node | Detail |
|---|---|---|
| ARM64 image requirement | `sandbox-pi` | All container images must support `linux/arm64` |
| No systemd | `appliance-pi` | Uses OpenRC + busybox; `ansible.builtin.service` maps to OpenRC init scripts |
| Package manager | `appliance-pi` | `apk` via `community.general.apk` module — not `apt` or `yum` |
| Port conflicts | `sandbox-pi` | Host port `8080` is occupied by a `python3` service; avoid binding containers to it |

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (.99)
  │       └── Docker containers, ARM64 workloads
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (.167)
          └── Alpine services via OpenRC, apk packages
```

All configuration flows unidirectionally from `ai-master` outward. No target node pulls configuration — Ansible pushes state on every run, making the control node the single authoritative source for desired configuration across the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:35 UTC.*
