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

### Inventory Structure (`sandbox/hosts.yml`)
The inventory uses a standard YAML hierarchy:

```
all → children → sandbox / appliance
```

Connections use **SSH** with the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. A prior lesson learned: play-level list syntax combined with `ansible_connection: local` risked executing tasks locally on `ai-master` instead of SSH-ing to the target node. The current structure prevents this.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP
When deploying a new service, the standard operating procedure is:

1. **Select the target node** (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is running via systemd or OpenRC.
5. **Verify** — Check service status and logs.

### Pre-Flight Connectivity Check
Before running any staging playbook, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and key authentication before any destructive or state-changing tasks fire.

### Post-Deployment Hygiene
- **Git commit** all changes to the `homelab-iac` repository.
- **Update wiki** — Link the runbook in `home.md` and update the service inventory.

### Known Port Constraints
Port conflicts are a documented risk. For example, on `sandbox-pi` (`192.168.1.99`), port `8080` is already occupied by a `python3` service listening on `0.0.0.0:8080`. Attempting to bind a container to that port will fail with `address already in use`. Always check existing listeners before assigning host ports.

---

## Key Paths Reference

| Path | Purpose |
|------|---------|
| `~/homelab-iac/playbooks/` | Service deployment playbooks |
| `~/homelab-iac/hardware/` | Per-node hardware specs |
| `~/homelab-iac/docs/LESSONS.md` | Engineering log |
| `/home/maynard/.hermes/inventories/sandbox/hosts.yml` | Sandbox inventory |
| `/home/maynard/.ssh/id_ed25519_homelab` | SSH key for node access |
| `lab-runner/iac_gate.py` | Pre-execution validation gate |

---

## Lessons Learned (Operational)

- **Never use `ansible_connection: local`** in inventory files targeting remote nodes — it silently executes on the control node.
- **Always ping before playbook execution** to catch SSH or key issues early.
- **Check port availability** before assigning container or service ports on shared nodes.
- **Commit and document** every deployment — the `homelab-iac` repo and wiki must stay in sync with live state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:06 AM EST.*
