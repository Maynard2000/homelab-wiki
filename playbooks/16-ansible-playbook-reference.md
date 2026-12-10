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
- **`reset_sandbox` tool** — a verified mutating tool (`lab-runner/tools/reset_sandbox.py`) that performs an immutable overlayroot reset on the sandbox node, gated behind a confirmation fence.

---

## 2. What Each Service / Component Does

### Inventory System

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node. A stale `host_vars/sandbox-pi.yml` override with `ansible_connection: local` was also discovered and removed — it silently overrode the corrected `hosts.yml` and ran playbooks on the wrong machine.

**Verified working pattern:** Always run a ping test before executing new staging playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### SSH Connectivity

Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are confirmed active on `sandbox-pi`. The public key was installed via `ssh-copy-id` to the `maynard` user on each target.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` and used for containerized service deployment. A known constraint: **port `8080` is reserved** on `sandbox-pi` because an existing `python3` service already listens on `0.0.0.0:8080`. Container port bindings must avoid this port to prevent `address already in use` failures.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this tool performs an **immutable overlayroot reset** on the sandbox node. It reads the homelab-iac `inventory.ini` to locate the sandbox node by hostname, then executes the reset. It is gated behind a **confirmation fence** — the tool will not execute without explicit confirmation, preventing accidental sandbox destruction. The tool also verifies the boot timestamp change after reset to confirm success.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` follows this hierarchy:

```
all
 └── children
      ├── sandbox    → sandbox-pi (192.168.1.99)
      └── appliance  → appliance-pi (192.168.1.167)
```

Each group maps to a single target node. The `reset_sandbox` tool reads from `inventory.ini` (the homelab-iac inventory) to resolve node IP and hostname programmatically.

### SSH & Authentication Flow

1. Control node `ai-master` (`192.168.1.102`) holds the private key at `/home/maynard/.ssh/id_ed25519_homelab`.
2. The corresponding public key is installed on both targets under `maynard@<target>`.
3. Ansible connects via SSH (not `local` connection) — the `ansible_connection: local` override was removed from both `hosts.yml` and the stale `host_vars/sandbox-pi.yml`.
4. Passwordless `sudo` is configured on targets, allowing Ansible to execute privileged tasks without interactive password prompts.

### Playbook Execution Pattern

- Playbooks live under `/home/maynard/.hermes/playbooks/`.
- They are invoked with the inventory flag: `ansible-playbook -i /home/maynard/.hermes/inventories/sandbox/hosts.yml <playbook>.yml`.
- Before any new playbook run, a connectivity check (`-m ping`) is performed against the target group.

### `reset_sandbox` Execution Flow

1. Tool reads `inventory.ini` to parse all nodes.
2. Locates the sandbox node by hostname match.
3. Extracts the node's IP and hostname.
4. Passes through the confirmation gate (mutating tool fence).
5. Executes the overlayroot reset on the sandbox node.
6. Verifies success by checking the boot timestamp change.

### Port Constraints on `sandbox-pi`

| Port | Status | Notes |
|---|---|---|
| `8080` | **Occupied** | `python3` service on `0.0.0.0:8080` |
| `80` | Available | Can be bound to a non-8080 host port |

When deploying containers on `sandbox-pi`, avoid binding to host port `8080`. Use alternative host ports (e.g., `8081`, `9090`) to prevent conflicts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:21 AM EST.*
