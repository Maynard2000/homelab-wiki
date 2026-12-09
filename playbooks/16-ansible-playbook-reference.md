# Ansible Playbook Reference – Full Catalog with Variables and Usage

> **Author:** Raphael (`ai-master`) · **Scope:** Homelab IaC playbooks, inventory structure, and deployment patterns across `sandbox-pi` and `appliance-pi`.

---

## 1. What Is Installed & Configured

The homelab's Infrastructure-as-Code layer is built around **Ansible**, managed from the control node `ai-master` (`192.168.1.102`). Two target nodes are provisioned:

| Node (`IP`) | OS / Init | Role |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi (Linux) | Container prototyping & staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux (OpenRC, busybox) | Production appliance |

Key components in place:

- **Ansible inventory** at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` — standard YAML hierarchy (`all → children → sandbox / appliance`).
- **SSH key** `/home/maynard/.ssh/id_ed25519_homelab` — deployed to both targets via `ssh-copy-id`, enabling passwordless SSH and passwordless `sudo`.
- **Docker** — active on `sandbox-pi`; used for containerized service deployment.
- **Playbooks** — stored under `/home/maynard/.hermes/playbooks/` (e.g., `deploy-gpt-sovits.yml`).

---

## 2. What Each Service / Component Does

### Inventory System

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node. A stale `host_vars/sandbox-pi.yml` override with `ansible_connection: local` was also discovered and removed — it silently overrode the corrected `hosts.yml` and ran playbooks on the wrong machine.

### SSH Connectivity

Passwordless SSH is established using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. This key was pushed to both `sandbox-pi` and `appliance-pi` via `ssh-copy-id`. Passwordless `sudo` is configured on both targets, allowing Ansible to execute privileged tasks without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services. A known constraint: **port `8080` is reserved** on `sandbox-pi` because an existing `python3` service already binds `0.0.0.0:8080`. Container port mappings must avoid this port to prevent `address already in use` failures.

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. The standard workflow for bringing up a new service follows the runbook SOP:

1. Select the target node (e.g., `sandbox-pi`, `appliance-pi`).
2. Create the service directory on the node (e.g., `/opt/<service>`).
3. Deploy via Ansible playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. Start and verify the service.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` uses a clean YAML group hierarchy:

```
all
 └── children
      ├── sandbox    → sandbox-pi (192.168.1.99)
      └── appliance  → appliance-pi (192.168.1.167)
```

Each group maps to its target node. Ansible resolves connections via SSH using the homelab key — no `ansible_connection: local` overrides exist.

### Pre-Flight Verification

Before running any new staging playbook, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and correct group targeting before any state-changing tasks execute.

### Port Constraints on `sandbox-pi`

| Port | Status |
|---|---|
| `8080` | **Reserved** — `python3` service active |
| Other ports | Available for container mapping |

When deploying Docker containers via Ansible on `sandbox-pi`, avoid binding host port `8080`. Use alternative ports (e.g., `8081`, `9090`) to prevent conflicts.

### Known Pitfalls & Lessons

- **Stale `host_vars` overrides:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode the corrected `hosts.yml`, causing playbooks to run on `ai-master` instead of the intended target. Always audit `host_vars/` directories when debugging unexpected execution behavior.
- **Play-level list syntax:** Using inline host lists in plays instead of inventory groups led to connection misconfiguration. The fix was converting to standard `all → children` YAML structure.
- **Port collisions:** Container deployments on `sandbox-pi` must account for the pre-existing `python3` listener on `8080`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:54 AM EST.*
