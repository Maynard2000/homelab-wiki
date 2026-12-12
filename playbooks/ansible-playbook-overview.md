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
2. **ansible-lint** — Runs community best-practice checks against the playbook.
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the live inventory to catch variable resolution and role-loading errors.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` for a dry-run that shows exactly what would change without mutating the target node.

Each stage captures stdout and stderr, trims output to the first 25 lines on failure, and returns a clear `[STAGE FAILED]` message. This prevents broken playbooks from ever reaching production nodes.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. These are the executable units of deployment — they contain the tasks, handlers, and role references that actually configure a node.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a strict sequence:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`) based on workload requirements.
2. **Prepare the directory** — Create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the corresponding playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is started and enabled using the appropriate init system (**systemd** or **OpenRC**).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Verification and Rollback

- **Health check:** Run a health-check command to verify the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues are found, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git commit:** Commit all changes to the `homelab-iac` repository.
- **Update wiki:** Link the runbook in `home.md` and update the services documentation.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  roles & services per node
hardware/*.yaml     ──provides──▶  node-specific specs (UUIDs, GPUs)
playbooks/*.yml     ──executes──▶  actual configuration on nodes
iac_gate.py         ──validates──▶  every playbook before execution
```

The IaC gate sits between authoring and execution. A playbook is never run directly — it must pass through `iac_gate.py` first. This creates a safety net: formatting errors, lint violations, and syntax mistakes are caught locally before they can destabilize a remote node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is managed declaratively — no manual SSH-and-hope. Ansible playbooks *are* the infrastructure. |
| **YAML** | YAML Ain't Markup Language | The config format for inventories, hardware specs, and playbooks. Human-readable but indentation-sensitive. |
| **SOP** | Standard Operating Procedure | The documented step-by-step for bringing up services consistently. |
| **UUID** | Universally Unique Identifier | Used in hardware inventory to identify disks unambiguously across reboots and re-plugs. |
| **GPU** | Graphics Processing Unit | Some nodes (e.g., `orin`) are selected specifically for GPU workloads; hardware YAML tracks these. |
| **CI** | Continuous Integration | The `iac_gate.py` pipeline acts as a mini-CI: lint, syntax-check, and dry-run before any real execution. |
| **Dry-run** | `--check --diff` mode | Ansible's "show me what you'd do without doing it" mode — critical for safe validation. |
| **Init system** | systemd / OpenRC | The process supervisor that starts and enables services at boot. Playbooks configure these units. |
| **Fail-fast** | Sequential gate with early exit | The validation pipeline stops at the first failure, saving time and preventing cascading errors. |
| **Manifest** | `profile_infra.yaml` | The high-level "wants file" — declares desired state without prescribing implementation details. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:32 AM EST.*
