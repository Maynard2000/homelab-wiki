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

An optional fourth stage, **check-diff**, can be enabled to perform a dry-run (`--check --diff`) showing exactly what would change without applying it.

---

## How It All Wires Together

### Service Bring-Up SOP

When deploying a new service, the standard operating procedure follows a strict sequence:

1. **Select the target node** — Choose the appropriate node based on workload fit (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** — Create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the corresponding playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is started and enabled using the appropriate init system (**systemd** or **OpenRC**).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Verification & Rollback

After deployment, the SOP mandates:

- **Health check** — Run a health check command to verify the service is functioning.
- **Log review** — Inspect service logs for errors or warnings.
- **Rollback** — If issues are found, roll back the deployment and troubleshoot before retrying.

### Post-Deployment Hygiene

Once a service is confirmed healthy:

- **Git commit** — Commit all changes to the `homelab-iac` repository.
- **Update wiki** — Link the runbook in `home.md` and update the services documentation.

---

## Data Flow Summary

```
profile_infra.yaml          ← declares desired state
        │
        ▼
hardware/<node>.yaml        ← provides hardware facts
        │
        ▼
playbooks/<service>.yml     ← executes deployment tasks
        │
        ▼
iac_gate.py                 ← validates before execution
        │
        ▼
ansible-playbook            ← runs against inventory
        │
        ▼
/opt/<service>              ← deployed artifact on target node
```

The inventory files under `/home/maynard/.hermes/inventories/` map hostnames to IP addresses and group nodes by role. Playbooks reference these groups to target the correct machines. Hardware YAML files supply node-specific facts (GPU presence, disk UUIDs) so that a single playbook can adapt to heterogeneous hardware without conditional hacks.

---

## Key Lessons Learned

Per `docs/LESSONS.md`, a notable past issue involved the inventory path at `/home/maynard/.hermes/inventories/` — reinforcing that inventory file locations must be kept consistent and documented to avoid deployment failures. Always verify the inventory path resolves correctly before running syntax checks or live playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:16 PM EST.*
