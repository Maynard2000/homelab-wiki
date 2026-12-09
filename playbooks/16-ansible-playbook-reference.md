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

Passwordless SSH is established using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. The public half was pushed to both `sandbox-pi` and `appliance-pi` via `ssh-copy-id`. Passwordless `sudo` is active on both targets, allowing Ansible tasks to escalate privileges without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` and serves as the container runtime for prototyping services. One important constraint discovered during testing: **port `8080` is already occupied** on `sandbox-pi` by an existing `python3` service bound to `0.0.0.0:8080`. Any container that needs a web-facing port must avoid `8080` or the existing service must be stopped first.

### Playbook Directory

Playbooks live under `/home/maynard/.hermes/playbooks/`. The service bring-up SOP (runbook) prescribes the standard workflow:

1. Select the target node (e.g., `sandbox-pi`, `appliance-pi`).
2. Create the service directory on the node (e.g., `/opt/<service>`).
3. Deploy via an Ansible playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. Start and verify the service.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` follows this hierarchy:

```
all
 └─ children
     ├─ sandbox    → sandbox-pi (192.168.1.99)
     └─ appliance  → appliance-pi (192.168.1.167)
```

Each group maps to a single node. Connection variables (SSH user, key path) are set at the group or inventory level — **never** via stale `host_vars` overrides.

### Pre-Flight Verification

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and Python availability on the remote node. If the ping fails, check for leftover `host_vars` overrides or SSH key issues before proceeding.

### Port Reservation on `sandbox-pi`

| Port | Status | Occupied By |
|---|---|---|
| `8080` | **In use** | `python3` service (`0.0.0.0:8080`) |

When deploying containers on `sandbox-pi`, select an available host port. The `docker_container` Ansible module will fail with `address already in use` if a reserved port is targeted.

### Known Pitfalls & Lessons

- **`ansible_connection: local` in `host_vars`** — This override takes precedence over `hosts.yml` settings and silently runs tasks on the control node. Always audit `host_vars/` directories when a playbook behaves unexpectedly.
- **Play-level list syntax** — Using inline host lists in plays (instead of inventory groups) bypasses group variables and connection settings. The inventory file is the canonical source.
- **Port conflicts** — `sandbox-pi` has a persistent `python3` listener on `8080`. Plan container port mappings accordingly.

### Deployment Flow Summary

1. **Control node** (`ai-master` / `192.168.1.102`) initiates Ansible playbooks.
2. **Inventory** resolves target group → node IP → SSH connection via `id_ed25519_homelab`.
3. **Playbook** executes tasks on the remote node (Docker containers on `sandbox-pi`, system services on `appliance-pi`).
4. **Verification** via `ansible -m ping` or service health checks confirms successful deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:21 PM EST.*
