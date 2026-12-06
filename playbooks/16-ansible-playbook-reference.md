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

### Hardware-Agnostic Playbook Patterns

Playbooks are written to survive hardware upgrades, drive swaps, and node migrations without edits. They rely on:

- **Ansible facts** — `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` for runtime discovery.
- **Filesystem UUIDs/labels** — `UUID=...` references instead of device paths like `/dev/sda1`.
- **Capability checks** — e.g., `command -v nvidia-smi` to detect GPU availability before enabling GPU-dependent tasks.

A `hardware_inventory` and `discover_nodes` module serve as the sole source of truth for live hardware specs, keeping playbooks decoupled from physical topology.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
├── children
│   ├── sandbox        → sandbox-pi (192.168.1.99)
│   └── appliance      → appliance-pi (192.168.1.167)
```

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. Before any playbook run, connectivity is verified with:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This ping check is the mandatory pre-flight — it catches SSH failures, wrong `ansible_connection` values, and stale `host_vars` overrides before a playbook can silently target the wrong machine.

### Playbook Execution Flow

1. **Control node** (`ai-master`) invokes `ansible-playbook` with the inventory path.
2. Ansible resolves the target group (`sandbox` or `appliance`) from `hosts.yml`.
3. SSH connection is established using `/home/maynard/.ssh/id_ed25519_homelab` — no password prompt, no interactive `sudo`.
4. Tasks execute on the remote node. Privilege escalation is implicit (passwordless `sudo`).

### Node-Specific Package & Service Management

| Concern | `sandbox-pi` (ARM64 Linux) | `appliance-pi` (Alpine) |
|---|---|---|
| Package manager | Standard (apt/dnf) | `community.general.apk` |
| Init system | systemd | OpenRC (no systemd, busybox) |
| Service module | `ansible.builtin.service` | `ansible.builtin.service` (OpenRC-compatible) |
| Container runtime | Docker via `ansible.builtin.docker_container` | Not yet deployed |

### Port Bindings & Conflict Avoidance

Port allocation on `sandbox-pi` requires awareness of existing host services. Documented conflict:

| Host Port | Occupied By | Impact |
|---|---|---|
| `8080` | `python3` service on `0.0.0.0:8080` | Container port binding fails with `address already in use` |
| `9880` | GPT-SoVITS backend | Used by `deploy-gpt-sovits.yml`; readiness checked via `wait_for` |

### Key Lessons Encoded in the IaC

| Lesson | Root Cause | Fix Applied |
|---|---|---|
| `ansible_connection: local` ran playbooks on control node | Play-level list syntax in `hosts.yml` | Converted to standard YAML `all → children` hierarchy |
| Stale `host_vars` override | Leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` | File removed; SSH key re-deployed via `ssh-copy-id` |
| Port `8080` conflict | Existing `python3` service on host | Container port mapping must avoid `8080` |
| ARM64 image compatibility | `sandbox-pi` is ARM64 | Always verify container images support `linux/arm64` |

### File Layout Summary

```
/home/maynard/
├── .ssh/
│   └── id_ed25519_homelab          # SSH private key for both targets
├── .hermes/
│   ├── inventories/
│   │   └── sandbox/
│   │       └── hosts.yml           # Inventory (all → children → sandbox/appliance)
│   └── playbooks/
│       └── deploy-gpt-sovits.yml   # GPT-SoVITS container deployment
```

Every playbook run starts from `ai-master`, targets a named group from `hosts.yml`, connects over SSH with the homelab key, and executes tasks remotely — no local execution, no interactive prompts, no stale overrides.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:40 UTC.*
