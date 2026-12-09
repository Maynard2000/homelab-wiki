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

Both target nodes accept passwordless SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. The public key was pushed to `maynard@192.168.1.99` and `maynard@192.168.1.167` via `ssh-copy-id`. Passwordless `sudo` is configured on both nodes, allowing Ansible to execute privileged tasks without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services. One important constraint: **port `8080` is reserved** on this node — a `python3` service already binds `0.0.0.0:8080`, so any container attempting to map to host port `8080` will fail with `address already in use`. Plan container port mappings accordingly.

### Playbook Directory

Playbooks live under `/home/maynard/.hermes/playbooks/`. Each playbook targets a specific service or host group. The standard deployment workflow (per the service bring-up SOP) is:

1. Select the target node (`sandbox-pi`, `appliance-pi`, or future nodes like `orin`, `pi4-worker-01`).
2. Create the service directory on the node (e.g., `/opt/<service>`).
3. Run the Ansible playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. Start and verify the service.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` follows this hierarchy:

```
all
 └── children
      ├── sandbox      → sandbox-pi (192.168.1.99)
      └── appliance    → appliance-pi (192.168.1.167)
```

Each group maps to a single node with SSH connection settings pointing to the correct IP and key file. There are **no** `host_vars` overrides — the stale `host_vars/sandbox-pi.yml` was removed to prevent silent connection misrouting.

### Pre-Flight Verification

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and Python availability on the remote node before any state-changing tasks execute.

### Port Constraints on `sandbox-pi`

| Port | Status | Notes |
|---|---|---|
| `8080` | **Occupied** | `python3` service on `0.0.0.0:8080` |

When deploying containers on `sandbox-pi`, avoid mapping to host port `8080`. Use alternative ports (e.g., `8081`, `9090`) or free the existing service first.

### Data Flow Summary

1. **Control node** (`ai-master` / `192.168.1.102`) reads inventory from `hosts.yml`.
2. Ansible resolves the target group (`sandbox` or `appliance`) and connects via SSH using `id_ed25519_homelab`.
3. Playbooks execute tasks remotely — installing packages, pulling Docker images, writing config files, and starting services.
4. On `sandbox-pi`, Docker containers run with explicit port mappings that respect the `8080` reservation.
5. On `appliance-pi`, services run natively under OpenRC (no Docker dependency).

### Lessons Learned (Operational Guardrails)

- **Never use `ansible_connection: local`** in inventory or `host_vars` unless intentionally targeting the control node.
- **Always ping before deploying** — a one-liner that catches misconfigurations early.
- **Check port availability** on `sandbox-pi` before binding container ports; `8080` is taken.
- **No stale `host_vars`** — keep all connection variables in `hosts.yml` to avoid override conflicts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:00 AM EST.*
