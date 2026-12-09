# Ansible Playbook Overview

## What Is Installed and Configured

The homelab uses **Ansible** as its primary Infrastructure-as-Code (IaC) engine for provisioning and configuring nodes. The setup includes:

- **Ansible** (`ansible-playbook`, `ansible-lint`) installed at `/usr/bin/`
- **yamllint** at `/usr/bin/yamllint` for YAML style enforcement
- A **custom IaC gate** (`lab-runner/iac_gate.py`) that validates every playbook before execution
- **Inventory files** stored under `/home/maynard/.hermes/inventories/` (e.g., `sandbox/hosts.yml`)
- **Hardware inventory** defined in `~/homelab-iac/hardware/<node>.yaml`
- **Role/service definitions** declared in `profile_infra.yaml`

---

## What Each Component Does

### `profile_infra.yaml`
The **declarative role manifest**. It lists which roles and services each node should run. It is intentionally kept high-level — it says *what* a node should be, not *how* to build it.

### `hardware_inventory` (`~/homelab-iac/hardware/<node>.yaml`)
The **sole source of truth for hardware specs** (CPU, GPU, disk UUIDs, etc.). Playbooks read from this rather than hard-coding hardware details, keeping them portable across nodes.

### `iac_gate.py` — The Validation Pipeline
Every playbook must pass a **three-stage gate** before execution:

1. **yamllint** — Enforces YAML formatting (max line length 140 characters).
2. **ansible-lint** — Runs community best-practice checks on the playbook structure.
3. **syntax-check** — Runs `ansible-playbook --syntax-check` against the live inventory to confirm variable resolution and task validity.

An optional fourth stage, **check-diff**, can be enabled to perform a dry-run (`--check --diff`) showing exactly what would change without applying anything. If any stage fails, the playbook is blocked.

### Inventory Files (`/home/maynard/.hermes/inventories/`)
Inventory files define which hosts Ansible targets and how to reach them. The canonical structure uses standard YAML grouping:

```
all
 └─ children
     ├─ sandbox
     └─ appliance
```

SSH connections use the dedicated key at `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **never use `ansible_connection: local`** at the play level — this risks executing tasks on the control node (`ai-master`) instead of the intended remote target.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP
The standard workflow for deploying any new service follows a defined sequence:

1. **Select target node** (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** using playbooks stored at `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** the service via systemd or OpenRC.
5. **Verify** by checking service status and logs.

### Pre-Flight Connectivity Check
Before running any new staging playbook, always verify SSH reachability:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms the inventory resolves correctly and the target node is reachable over SSH before any destructive or state-changing tasks execute.

### Post-Deployment Hygiene
After a successful deployment:

- **Git commit** all changes to the `homelab-iac` repository.
- **Update the wiki** — link the runbook in `home.md` and update the service inventory.
- **Health check** — run a verification command and review logs for errors.
- **Rollback** if issues are found — revert the deployment and troubleshoot.

### Known Port Constraints
Port conflicts are a recurring hazard. For example, on `sandbox-pi` (`192.168.1.99`), port `8080` is already occupied by a `python3` service listening on `0.0.0.0:8080`. Any container or service binding to that port will fail with `address already in use`. Always check existing listeners before assigning ports.

### Data Flow Summary

| Component | Role |
|---|---|
| `profile_infra.yaml` | Declares desired state per node |
| `hardware/<node>.yaml` | Provides hardware facts |
| `iac_gate.py` | Validates before execution |
| `playbooks/<service>.yml` | Executes deployment tasks |
| `inventories/sandbox/hosts.yml` | Maps hosts and SSH config |

The flow is: **manifest → gate → playbook → target node → verify → commit**. Each stage is a checkpoint that prevents bad state from propagating downstream.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:19 PM EST.*
