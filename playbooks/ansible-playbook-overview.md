# Ansible Playbook Overview

## What Is Installed and Configured

The homelab uses **Ansible** as its primary Infrastructure-as-Code (IaC) engine for provisioning and configuring nodes. The setup includes:

- **Ansible** (`ansible-playbook`, `ansible-lint`) installed at `/usr/bin/`
- **yamllint** at `/usr/bin/yamllint` for YAML style enforcement
- A **custom IaC gate** (`lab-runner/iac_gate.py`) that validates every playbook before it is allowed to run
- **Inventory files** stored under `/home/maynard/.hermes/inventories/` (e.g., `sandbox/hosts.yml`)
- **Hardware inventory** defined in `~/homelab-iac/hardware/<node>.yaml` (`hardware_inventory`)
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

An optional fourth stage, **check-diff**, can be enabled to perform a dry-run (`--check --diff`) showing exactly what would change without applying anything.

If any stage fails, the playbook is **blocked** — it never reaches the target node.

---

## Inventory Structure

Inventory files live under `/home/maynard/.hermes/inventories/`. The canonical structure uses standard YAML grouping:

```
all
 └── children
      ├── sandbox
      └── appliance
```

SSH connections use the dedicated key at `/home/maynard/.ssh/id_ed25519_homelab`.

> **Lesson learned:** An earlier version used play-level list syntax and `ansible_connection: local`, which risked executing tasks locally on `ai-master` instead of SSH-ing to the target. This was corrected to the standard group-based structure.

**Always verify connectivity before running a new playbook:**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

---

## Service Deployment Workflow

Per the **Service Bringup SOP**, deploying a new service follows a strict five-step sequence:

1. **Select the target node** from the inventory (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare the directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** using the playbook at `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** the service using the appropriate init system (systemd or OpenRC).
5. **Verify** by checking service status and logs.

### Post-Deployment Hygiene

- **Git commit** all changes to the `homelab-iac` repository.
- **Update the wiki** — link the runbook in `home.md` and update the service inventory.

---

## Known Port Constraints

Port conflicts are a recurring pitfall. A documented lesson from `sandbox-pi` (`192.168.1.99`):

- Port **8080** is already occupied by an existing `python3` service listening on `0.0.0.0:8080`.
- Attempting to bind a container to host port `8080` will fail with `address already in use`.
- Always check for port availability before assigning host-level bindings.

---

## How It All Wires Together

```
profile_infra.yaml          ← declares desired state
        │
        ▼
  iac_gate.py               ← validates (yamllint → ansible-lint → syntax-check)
        │
        ▼
  inventory (hosts.yml)     ← resolves target nodes + SSH config
        │
        ▼
  playbooks/<service>.yml   ← executes on target, reads hardware_inventory
        │
        ▼
  systemd / OpenRC          ← service started, enabled, verified
        │
        ▼
  git commit + wiki update  ← post-deploy hygiene
```

The IaC gate sits between intent (the manifest) and execution (the playbook run), ensuring nothing reaches a node without passing validation first.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:54 AM EST.*
