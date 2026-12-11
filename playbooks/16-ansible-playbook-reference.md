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

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node.

A stale `host_vars/sandbox-pi.yml` override file previously existed that re-introduced `ansible_connection: local`, silently overriding `hosts.yml` and running tasks locally on `ai-master` (`192.168.1.102`). That file has been **removed**. The verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run this ping check before executing any new staging playbook.

### SSH & Privilege Escalation

Passwordless SSH is established by copying the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` to `maynard@192.168.1.99` (and `appliance-pi`) via `ssh-copy-id`. Both nodes now accept passwordless SSH and execute Docker/Ansible tasks with passwordless `sudo`.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`). A known constraint: **port `8080` is reserved** — an existing `python3` service already listens on `0.0.0.0:8080`. Container port mappings must avoid this port or they will fail with `address already in use`.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this tool performs an **immutable overlayroot reset** on the sandbox node. It:

- Reads the homelab-iac `inventory.ini` to discover nodes.
- Locates the sandbox node by hostname/IP from inventory.
- Executes the overlayroot reset and verifies the boot timestamp changed post-reset.
- Is gated behind a **confirmation fence** — it is classified as a mutating tool and requires explicit confirmation before execution.
- Includes hardened fence/think stripping and syntax retry logic for safe invocation.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (192.168.1.102)
  │
  ├── Ansible Control Node
  │     ├── Inventory: /home/maynard/.hermes/inventories/sandbox/hosts.yml
  │     ├── Playbooks: /home/maynard/.hermes/playbooks/
  │     └── SSH Key:   /home/maynard/.ssh/id_ed25519_homelab
  │
  ├── SSH → sandbox-pi (192.168.1.99)
  │     ├── Docker (containerized services)
  │     ├── Port 8080 reserved (python3 service)
  │     └── overlayroot (immutable FS, resettable via reset_sandbox)
  │
  └── SSH → appliance-pi (192.168.1.167)
        └── Alpine Linux production appliance
```

### Inventory Structure

The inventory uses standard YAML groups:

- `all` → `children` → `sandbox` (contains `sandbox-pi`) and `appliance` (contains `appliance-pi`).
- Connection is via SSH using the dedicated ed25519 key — **never** `ansible_connection: local`.
- The `reset_sandbox` tool reads from the homelab-iac `inventory.ini` to resolve node IPs and hostnames programmatically.

### Deployment Patterns

1. **Ping verification** — always confirm connectivity with `ansible -i <inventory> <group> -m ping` before running playbooks.
2. **Playbook execution** — playbooks in `/home/maynard/.hermes/playbooks/` target specific inventory groups (`sandbox` or `appliance`).
3. **Container deployment** — Docker tasks on `sandbox-pi` must avoid port `8080`; use alternative host port mappings.
4. **Sandbox reset** — invoke `reset_sandbox` through the lab-runner tool chain with confirmation; the tool verifies boot timestamp change to confirm the overlayroot was actually reset.

### Lessons Learned (Operational Guardrails)

| Pitfall | Fix |
|---|---|
| `ansible_connection: local` in inventory | Use SSH with dedicated key |
| Stale `host_vars` override file | Removed; never re-add |
| Port `8080` conflict on `sandbox-pi` | Choose alternate host port |
| Unverified playbook execution | Always ping first |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:47 PM EST.*
