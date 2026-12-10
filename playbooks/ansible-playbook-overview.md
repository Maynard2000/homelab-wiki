# Ansible Playbook Overview

## What Is Installed and Configured

The homelab uses **Ansible** as its primary Infrastructure-as-Code (IaC) engine for provisioning and configuring all nodes. The core toolchain includes:

- **Ansible** (`ansible-playbook`, `ansible-lint`) installed at `/usr/bin/`
- **yamllint** at `/usr/bin/yamllint` for YAML style enforcement
- A **custom IaC gate** (`lab-runner/iac_gate.py`) that validates every playbook before execution
- **Inventory files** stored under `/home/maynard/.hermes/inventories/` (e.g., `sandbox/hosts.yml`)
- **Hardware inventory** defined in `~/homelab-iac/hardware/<node>.yaml`
- **Role/service definitions** declared in `profile_infra.yaml`
- **Playbooks** stored in `~/homelab-iac/playbooks/<service>.yml`

---

## What Each Component Does

### `profile_infra.yaml`

The **declarative role manifest**. It lists which roles and services each node should run. It is intentionally kept high-level — it says *what* a node should be, not *how* to build it.

### Hardware Inventory (`~/homelab-iac/hardware/<node>.yaml`)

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
all → children → sandbox / appliance
```

SSH connections use the dedicated key at `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **never use `ansible_connection: local`** in inventory files, as this risks executing playbooks locally on `ai-master` instead of SSH-ing to the target node.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

Deploying a new service follows a strict five-step process:

1. **Select Target Node** — Choose the appropriate node (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service** — Run the relevant Ansible playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service** — Ensure the service is started and enabled via **systemd** or **OpenRC**.
5. **Verify Service** — Check status and logs to confirm it is running correctly.

### Pre-Flight Connectivity Check

Before running any new staging playbook, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and prevents accidental local execution.

### Verification and Rollback

After deployment:

- **Health Check** — Run a health check command to verify the service is functioning.
- **Logs** — Review service logs for errors or warnings.
- **Rollback** — If issues are found, rollback the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit** — Commit all changes to the `homelab-iac` repository.
- **Update Wiki** — Link the runbook in `home.md` and update the service documentation.

---

## Known Pitfalls and Lessons

### Inventory Syntax Trap

A past issue with `sandbox/hosts.yml` used play-level list syntax and `ansible_connection: local`, which caused playbooks to execute locally on `ai-master` (`192.168.1.99` target was ignored). The fix was converting to the standard `all → children → sandbox / appliance` YAML structure with explicit SSH configuration.

### Reserved Port Conflicts

On `sandbox-pi` (`192.168.1.99`), port `8080` is already occupied by an existing `python3` service listening on `0.0.0.0:8080`. Any container or service binding to that port will fail with `address already in use`. Always check port availability before deploying.

### Data Flow Summary

```
profile_infra.yaml (what to run)
        ↓
hardware/<node>.yaml (hardware specs)
        ↓
playbooks/<service>.yml (how to deploy)
        ↓
iac_gate.py (validate: yamllint → ansible-lint → syntax-check)
        ↓
inventory/hosts.yml (where to run)
        ↓
target node (systemd/OpenRC service)
```

All playbooks live in `~/homelab-iac/playbooks/`, are version-controlled in the `homelab-iac` repository, and must pass the full IaC gate before any changes reach production nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:45 PM EST.*
