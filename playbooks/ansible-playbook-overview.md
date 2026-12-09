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

If any stage fails, the playbook is blocked from execution.

---

## Node Inventory

| Node | IP | Role |
|---|---|---|
| `sandbox-pi` | `192.168.1.99` | Sandbox / staging |
| `ai-master` | — | Control node |

> **Note:** The full node inventory (including `orin`, `appliance`, `pi4-worker-01`) is maintained in the discovered node inventory state and referenced by Ansible inventory groups.

---

## Inventory Structure

The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` uses a standard YAML hierarchy:

```
all
 └── children
      ├── sandbox
      └── appliance
```

- **Connection method:** SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`
- **Anti-pattern (fixed):** Previously used play-level list syntax with `ansible_connection: local`, which risked executing tasks locally on `ai-master` instead of SSH-ing to the target node. This was corrected to ensure proper remote execution.

**Verified working pattern:** Always run a connectivity check before executing new staging playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

---

## Service Deployment Workflow

Playbooks follow a standard bring-up SOP:

1. **Select target node** from the inventory (e.g., `sandbox-pi`, `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy service** using the relevant playbook at `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** the service via systemd or OpenRC.
5. **Verify** — check service status, review logs, run health checks.
6. **Rollback** if issues are found.

### Post-Deployment Hygiene
- Commit all changes to the `homelab-iac` repository.
- Update the wiki with the new service runbook.

---

## Lessons Learned & Gotchas

- **Reserved ports:** On `sandbox-pi` (`192.168.1.99`), port `8080` is already occupied by a `python3` service listening on `0.0.0.0:8080`. Attempting to bind a container to that port will fail with `address already in use`. Always check for port conflicts before deploying.
- **Inventory syntax matters:** Use standard `all → children → group` YAML structure. Avoid play-level list syntax or `ansible_connection: local` unless you explicitly intend local execution.
- **Always ping first:** Run `ansible -m ping` against the target group before any new playbook to confirm SSH connectivity and key validity.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:49 AM EST.*
