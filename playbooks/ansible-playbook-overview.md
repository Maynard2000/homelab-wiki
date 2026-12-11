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

The **declarative role manifest**. It lists which roles and services each node should run. It is intentionally kept high-level — it says *what* a node should be, not *how* to build it. This separation keeps the manifest readable and prevents hardware-specific details from leaking into role assignments.

### Hardware Inventory (`~/homelab-iac/hardware/<node>.yaml`)

The **sole source of truth for hardware specs** (CPU, GPU, disk UUIDs, etc.). Playbooks read from this file rather than hard-coding hardware details, keeping them portable across nodes. If a disk UUID changes or a GPU is swapped, you update one YAML file and every downstream playbook picks it up automatically.

### `iac_gate.py` — The Validation Pipeline

Every playbook must pass a **multi-stage gate** before execution. The gate runs checks sequentially and fails fast on the first error:

1. **yamllint** — Enforces YAML formatting (max line length 140 characters).
2. **ansible-lint** — Runs community best-practice linting against the playbook.
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the inventory to catch structural errors.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` to preview changes without applying them.

Each stage captures stdout and stderr. On failure, the gate returns the first 25 lines of output prefixed with the failing stage name, making triage immediate.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. These are the executable units that Ansible runs against target nodes. They follow the standard Ansible pattern: define hosts, apply roles, and configure services.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a strict sequence:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`) based on workload requirements.
2. **Prepare the directory** on the node — create `/opt/<service>` as the deployment root.
3. **Deploy via Ansible** — run the service-specific playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** the service using the node's init system (systemd or OpenRC).
5. **Verify** — check service status and review logs for errors.

### Post-Deployment Hygiene

After a successful deployment:

- **Git commit** all changes to the `homelab-iac` repository.
- **Update the wiki** — link the runbook in `home.md` and update the services index.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  which roles/services per node
hardware/*.yaml     ──provides──▶  node-specific specs (CPU, GPU, UUIDs)
playbooks/*.yml     ──executes──▶  configuration on target nodes
iac_gate.py         ──validates──▶  every playbook before it runs
```

The IaC gate sits between authoring and execution. No playbook reaches a node without passing all four validation stages. This prevents misconfigurations from propagating across the fleet.

### Inventory and Targeting

Ansible inventories live under `/home/maynard/.hermes/inventories/`. The inventory file maps hostnames to IP addresses and groups, allowing playbooks to target specific nodes or groups. The `--syntax-check` stage in the gate uses the inventory path to resolve host references at validation time.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is managed declaratively — no manual SSH config. Ansible is the IaC engine. |
| **YAML** | YAML Ain't Markup Language | The config format for playbooks, inventories, and hardware specs. Human-readable but indentation-sensitive. |
| **SOP** | Standard Operating Procedure | The service bring-up follows a documented SOP to ensure consistency and rollback-ability. |
| **GPU** | Graphics Processing Unit | Hardware specs (including GPU presence) are tracked in hardware inventory files so playbooks can conditionally configure GPU workloads. |
| **UUID** | Universally Unique Identifier | Disk UUIDs are used instead of device names (`/dev/sda`) because UUIDs persist across reboots and hardware changes. |
| **CI** | Continuous Integration | The `iac_gate.py` acts as a local CI gate — validating before execution, similar to how cloud CI pipelines validate before deploy. |
| **RAG** | Retrieval-Augmented Generation | Referenced in recent commits (`sync_rag`, `sync Qdrant`) — the homelab syncs documentation into a vector store for AI-assisted search. |
| **lint** | Linting (static analysis) | Automated style and correctness checks. `yamllint` checks formatting; `ansible-lint` checks Ansible best practices. |
| **diff** | Difference | The `--check --diff` mode shows what *would* change without making changes — a dry-run safety net. |
| **systemd** | System Daemon | The init system on most homelab nodes. Services are started and enabled via systemd units deployed by Ansible. |
| **OpenRC** | Open Run Control | An alternative init system used on some nodes (e.g., Alpine-based appliances). Playbooks must account for both. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:19 PM EST.*
