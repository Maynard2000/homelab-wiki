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

Both target nodes accept passwordless SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. The public key was installed via `ssh-copy-id` onto `maynard@192.168.1.99` (sandbox-pi) and the equivalent user on `appliance-pi`. Passwordless `sudo` is configured on both nodes, allowing Ansible to execute privileged tasks without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` and serves as the container runtime for prototyping services. One known constraint: **port `8080` is already occupied** on `sandbox-pi` by an existing `python3` service bound to `0.0.0.0:8080`. Any container that attempts to bind host port `8080` will fail with `address already in use`. Plan port mappings accordingly.

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. The standard workflow for bringing up a new service follows a defined SOP:

1. **Select target node** from inventory (e.g., `sandbox`, `appliance`).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. **Start and verify** the service is running.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` uses this hierarchy:

```
all
 └── children
      ├── sandbox      → sandbox-pi (192.168.1.99)
      └── appliance    → appliance-pi (192.168.1.167)
```

Each group maps to a single node. Ansible resolves SSH connections using the key at `/home/maynard/.ssh/id_ed25519_homelab`.

### Pre-Flight Verification

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and Python availability on the remote node before any state-changing tasks execute.

### Known Pitfalls & Lessons Learned

- **`ansible_connection: local` override:** A leftover `host_vars/sandbox-pi.yml` file silently forced local execution on `ai-master` instead of SSH-ing to `sandbox-pi`. This file has been removed. Always check for stray `host_vars` overrides when debugging unexpected local execution.
- **Port `8080` conflict on `sandbox-pi`:** A `python3` process already binds `0.0.0.0:8080`. Container port mappings must avoid this port or use an alternative host port.
- **Play-level list syntax:** The original inventory used inline list syntax at the play level, which is error-prone. The current standard YAML group structure (`all → children`) is the verified working pattern.

### Data Flow Summary

```
ai-master (192.168.1.102)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                   └── Docker containers
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
                                      └── Production services
```

All Ansible tasks originate from `ai-master`, authenticate via the dedicated SSH key, and execute remotely on the target node. No local execution fallback should exist — if `ansible_connection: local` appears anywhere in inventory or host vars, it is a misconfiguration that must be removed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:48 AM EST.*
