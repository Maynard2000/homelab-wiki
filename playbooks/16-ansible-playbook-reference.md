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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS text-to-speech backend. After container startup, it uses `ansible.builtin.wait_for` to poll `127.0.0.1:9880` with a 120-second timeout, ensuring the service is fully listening before downstream tasks proceed.

### Appliance-Pi Package & Service Management

Because `appliance-pi` runs Alpine Linux with OpenRC (no `systemd`, busybox userland), playbooks targeting it must use `community.general.apk` for package installation and `ansible.builtin.service` for service management — never `systemd`-specific modules.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
 └── children
      ├── sandbox        → sandbox-pi (192.168.1.99)
      └── appliance      → appliance-pi (192.168.1.167)
```

All connection variables (SSH key path, user, connection type) are set at the group or host level in `hosts.yml`. The `ansible_connection` variable must always resolve to `ssh` — never `local` — for remote targets.

### Pre-Flight Verification Pattern

Before running any new playbook against a target, the verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and Python availability on the remote node. If this fails, no playbook will succeed.

### Hardware-Agnostic Playbook Design

Playbooks are written to survive hardware upgrades and node migrations without edits. Key techniques:

| Technique | Purpose |
|---|---|
| `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) | Dynamic hardware discovery at runtime |
| Filesystem UUIDs/labels (`UUID=...`) | Stable mount references across drive swaps |
| Capability checks (`command -v nvidia-smi`) | Conditional GPU-dependent tasks |
| `hardware_inventory` / `discover_nodes` | Single source of truth for live hardware specs |

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       └── Docker containers (ARM64 images only)
  │       └── Port conflict check before binding
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
          └── apk packages (community.general.apk)
          └── OpenRC services (ansible.builtin.service)
```

### Known Port Allocations

| Port | Host | Service | Status |
|---|---|---|---|
| `8080` | `sandbox-pi` | `python3` (existing) | Occupied — do not bind containers here |
| `9880` | `sandbox-pi` | GPT-SoVITS backend | Deployed via playbook, polled with `wait_for` |

### Critical Rules (Quick Reference)

1. **Always verify `ansible_connection` is SSH** — never `local` — before running playbooks against `192.168.1.99`.
2. **Always verify container images support `linux/arm64`** for `sandbox-pi`.
3. **Use `community.general.apk` and `ansible.builtin.service`** on `appliance-pi` — no `systemd` modules.
4. **Check for port conflicts** on `sandbox-pi` before deploying containers.
5. **Run the ping module** as a pre-flight check before any new playbook execution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:58 PM EST.*
