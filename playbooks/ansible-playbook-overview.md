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
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the live inventory to confirm variable resolution and role references.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` to preview changes without applying them.

Each stage captures stdout and stderr. On failure, the gate returns the first 25 lines of output prefixed with the failing stage name, making triage immediate.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook. Playbooks are **idempotent** — running them repeatedly produces the same result without side effects. They reference roles, hardware inventory variables, and the central inventory file to target the correct nodes.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a strict sequence:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`) based on workload requirements.
2. **Prepare the directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the service-specific playbook (`~/homelab-iac/playbooks/<service>.yml`).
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
profile_infra.yaml  ──►  declares roles per node
hardware/*.yaml     ──►  provides node-specific specs
inventory hosts.yml ──►  maps hostnames to IPs
        │
        ▼
  iac_gate.py       ──►  validates playbook (yamllint → ansible-lint → syntax → check-diff)
        │
        ▼
  ansible-playbook  ──►  applies config to target node
        │
        ▼
  systemd / OpenRC  ──►  service started & enabled
```

### Key Design Principles

- **Separation of concerns:** Hardware specs, role assignments, and playbook logic live in separate files. Changing one does not break the others.
- **Fail-fast validation:** The IaC gate catches formatting, linting, and syntax errors before any change touches a live node.
- **Idempotency:** Playbooks can be re-run safely. This is critical for drift correction and recovery.
- **Git as source of truth:** All infrastructure definitions are version-controlled. Rollbacks are as simple as reverting a commit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in code (YAML playbooks, inventory files) rather than manual setup. This enables version control, reproducibility, and automated validation. |
| **YAML** | Yet Another Markup Language | The configuration format used for Ansible playbooks, inventory files, and hardware definitions. `yamllint` enforces style consistency. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for bringing up a new service, ensuring nothing is skipped. |
| **CI** | Continuous Integration | The `iac_gate.py` pipeline acts as a CI gate — every playbook change is validated automatically before deployment. |
| **UUID** | Universally Unique Identifier | Used in hardware inventory files to identify disks unambiguously, regardless of device naming changes. |
| **GPU** | Graphics Processing Unit | Some nodes (e.g., `orin`) have GPUs; hardware inventory files capture these specs so playbooks can configure them correctly. |
| **stdout / stderr** | Standard Output / Standard Error | The two output streams captured by `iac_gate.py` when running validation commands. Both are combined for error reporting. |
| **Idempotent** | — | A system property where running an operation multiple times produces the same result. Ansible playbooks are designed to be idempotent so re-runs are safe. |
| **systemd** | — | The init system and service manager on most homelab nodes. Playbooks ensure services are started and enabled via systemd units. |
| **OpenRC** | — | An alternative init system used on some nodes (e.g., those running Gentoo or Alpine). Playbooks support both systemd and OpenRC. |
| **Drift** | Configuration Drift | When a live node's actual state diverges from its declared state in code. Re-running idempotent playbooks corrects drift. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:03 PM EST.*
