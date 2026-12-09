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
Inventory files define **which nodes Ansible targets and how to reach them**. The canonical structure uses standard YAML grouping:

```
all → children → sandbox / appliance
```

Connections use **SSH** with the dedicated homelab key at `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: avoid `ansible_connection: local` at the play level, which risks executing tasks on the control node (`ai-master`) instead of the intended remote target.

---

## Node Inventory

| Node (`IP`) | Role |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | Sandbox / staging |
| `orin` | GPU / AI workloads |
| `appliance` | Dedicated appliance |
| `pi4-worker-01` | Worker node |

> **Note:** Always verify connectivity before running playbooks:
> `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping`

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP
The standard deployment flow follows a defined runbook:

1. **Select target node** from the inventory (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** using playbooks stored at `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** the service using the appropriate init system — **systemd** or **OpenRC** depending on the node's OS.
5. **Verify** by checking service status and logs.

### Post-Deployment Hygiene
- **Git commit** all changes to the `homelab-iac` repository.
- **Update wiki** by linking the runbook in `home.md` and updating the service inventory.

### Verification and Rollback
- **Health check:** Run a health check command to confirm the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues arise, revert the deployment and troubleshoot.

### Known Pitfalls
- **Reserved ports:** On `sandbox-pi` (`192.168.1.99`), port `8080` is already occupied by a `python3` service. Attempting to bind a container to host port `8080` will fail with `address already in use`. Always check port availability before deploying.
- **Inventory syntax:** Play-level list syntax combined with `ansible_connection: local` can silently redirect execution to the control node. Always use the standard `all → children` grouping structure with explicit SSH connections.

### Data Flow Summary

```
profile_infra.yaml (what to deploy)
        │
        ▼
  iac_gate.py (validate)
   ├─ yamllint
   ├─ ansible-lint
   └─ syntax-check
        │
        ▼
  ansible-playbook (execute)
   ├─ reads hardware/<node>.yaml
   └─ targets inventory hosts.yml
        │
        ▼
  Node receives service
   └─ systemd / OpenRC manages runtime
```

This pipeline ensures every change is **linted, validated, and syntax-checked** before it touches a live node, keeping the homelab stable and reproducible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:13 PM EST.*
