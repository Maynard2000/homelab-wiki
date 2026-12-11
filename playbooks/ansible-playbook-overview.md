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
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the live inventory to catch undefined variables or broken references.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` for a dry-run that shows exactly what would change without making any modifications.

Each stage captures stdout and stderr. On failure, the first 25 lines of output are returned so you get actionable feedback without flooding the log.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. These are the executable units that Ansible runs against target nodes. They follow the standard Ansible pattern: declare hosts, apply roles, and configure services.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a clear sequence:

1. **Select the target node** — Choose the appropriate node (e.g., `orin`, `appliance`, `worker-01`) based on workload requirements.
2. **Prepare the directory** — Create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is started and enabled using the appropriate init system (**systemd** or **OpenRC**).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Verification and Rollback

- **Health check** — Run a health check command to verify the service is functioning.
- **Log review** — Inspect service logs for errors or warnings.
- **Rollback** — If issues are found, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git commit** — Commit all changes to the `homelab-iac` repository.
- **Update wiki** — Link the runbook in `home.md` and update the services documentation.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  which roles/services per node
hardware/*.yaml     ──provides──▶  node-specific specs (CPU, GPU, disks)
playbooks/*.yml     ──executes──▶  configuration on target nodes
iac_gate.py         ──validates──▶  every playbook before it runs
```

The gate sits between authoring and execution. No playbook reaches a node without passing all four validation stages. This prevents misconfigurations from propagating across the fleet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in version-controlled YAML and playbooks rather than manual setup. Every change is auditable and reproducible. |
| **YAML** | Yet Another Markup Language | The configuration format used for inventories, hardware specs, and playbooks. yamllint enforces consistency. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for bringing up a new service, ensuring nothing is skipped. |
| **GPU** | Graphics Processing Unit | A hardware spec tracked in hardware inventory files; playbooks reference it for GPU-dependent services. |
| **CPU** | Central Processing Unit | Another hardware spec in the inventory; determines node capability and role assignment. |
| **Dry-run** | Check mode (`--check --diff`) | The optional fourth gate stage that simulates a playbook run without making changes, letting you preview diffs safely. |
| **Fail-fast** | Sequential validation with early exit | The gate stops at the first failing check, saving time and giving focused error output. |
| **Init system** | systemd / OpenRC | The service manager that starts and keeps services running after deployment. The homelab uses both depending on the node OS. |
| **Inventory** | Ansible inventory file | The mapping of hostnames to IP addresses and groups, telling Ansible which nodes to target. |
| **Role** | Ansible role | A reusable unit of configuration that `profile_infra.yaml` assigns to nodes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:04 PM EST.*
