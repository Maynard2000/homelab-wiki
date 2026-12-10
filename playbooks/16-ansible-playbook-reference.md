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

A stale `host_vars/sandbox-pi.yml` file previously overrode `hosts.yml` and forced local execution. That file has been **removed**. Both `sandbox-pi` and `appliance-pi` now connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

**Verified working pattern:** Always run a connectivity check before executing new playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Playbooks

Playbooks live under `/home/maynard/.hermes/playbooks/`. Each targets a named group (`sandbox` or `appliance`) from the inventory. Example: `deploy-gpt-sovits.yml` deploys a GPT-SoVITS container stack to the sandbox node.

### Docker on `sandbox-pi`

Docker is active and accessible via passwordless `sudo` on `sandbox-pi` (`192.168.1.99`). A known constraint: **port `8080` is occupied** by an existing `python3` service on that host. Container port mappings must avoid `8080` or the bind will fail with `address already in use`.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this tool performs an **immutable overlayroot reset** on the sandbox node. It:

- Reads the homelab-iac `inventory.ini` to locate the sandbox node by hostname/IP.
- Verifies the reset by checking the boot timestamp before and after.
- Is gated behind a **confirmation fence** — it requires explicit user confirmation before executing, and strips `fence`/`think` tokens from input to prevent accidental invocation.
- Is registered as a **mutating tool**, meaning it appears in the confirmation-gate pipeline alongside other destructive operations.

---

## 3. How It Is Deployed & Wired Together

### SSH & Authentication Flow

```
ai-master (192.168.1.102)
  │
  ├── SSH key: /home/maynard/.ssh/id_ed25519_homelab
  │     └── ssh-copy-id → maynard@sandbox-pi (192.168.1.99)
  │     └── ssh-copy-id → maynard@appliance-pi (192.168.1.167)
  │
  └── Passwordless sudo enabled on both targets
```

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` follows this hierarchy:

```
all
 └── children
      ├── sandbox    → sandbox-pi (192.168.1.99)
      └── appliance  → appliance-pi (192.168.1.167)
```

No `host_vars/` overrides exist. All connection variables (SSH key path, user) are defined at the group or host level in `hosts.yml` itself.

### Playbook Execution Pattern

1. **Pre-flight:** Ping the target group to confirm SSH connectivity.
2. **Execute:** Run the playbook with `-i` pointing to the inventory file.
3. **Verify:** Check service status or container health post-deploy.

### `reset_sandbox` Data Flow

1. Tool reads `inventory.ini` from the homelab-iac repo.
2. Parses nodes, identifies the sandbox node by hostname.
3. Captures current boot timestamp.
4. After user confirmation, triggers overlayroot reset on `sandbox-pi`.
5. Verifies success by confirming the boot timestamp changed.

### Port Constraints on `sandbox-pi`

| Port | Status |
|---|---|
| `8080` | **Occupied** — `python3` service on `0.0.0.0:8080` |
| Other ports | Available for container mapping |

When deploying containers, choose host ports other than `8080` to avoid bind conflicts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:36 PM EST.*
