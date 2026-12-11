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
2. **ansible-lint** — Runs community best-practice checks on the playbook structure.
3. **syntax-check** — Runs `ansible-playbook --syntax-check` against the live inventory to confirm variable resolution and task validity.
4. **check-diff** *(optional)* — Performs a dry-run (`--check --diff`) showing exactly what would change without applying anything.

The gate function `validate_playbook()` accepts a YAML path and an optional `run_check_diff` flag. Each stage captures stdout and stderr; on failure, the first 25 lines of output are returned for quick diagnosis.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

When deploying a new service, the standard operating procedure follows five steps:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`).
2. **Prepare the directory** on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** using the service-specific playbook at `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** the service using the appropriate init system — **systemd** or **OpenRC** depending on the node's OS.
5. **Verify** by checking service status and reviewing logs.

### Verification and Rollback

After deployment, the SOP mandates:

- **Health check** — Run a service-specific health command to confirm it is functioning.
- **Log review** — Scan logs for errors or warnings.
- **Rollback** — If issues are found, revert the deployment and troubleshoot before retrying.

### Post-Deployment Hygiene

Once a service is live and verified:

- **Git commit** all changes to the `homelab-iac` repository.
- **Update the wiki** — Link the runbook in `home.md` and update the services page.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  which roles/services per node
hardware/*.yaml     ──provides──▶  node-specific specs (UUIDs, GPUs)
playbooks/*.yml     ──executes──▶  actual configuration on nodes
iac_gate.py         ──validates──▶  every playbook before it runs
```

The gate sits between authoring and execution. A playbook that passes `iac_gate.py` is considered safe to run against the inventory. This prevents malformed YAML, lint violations, and syntax errors from ever reaching a live node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is managed declaratively — no manual SSH-and-hope. Ansible playbooks *are* the infrastructure. |
| **YAML** | Yet Another Markup Language | The configuration format for Ansible playbooks, inventories, and hardware specs. `yamllint` enforces consistency. |
| **SOP** | Standard Operating Procedure | The documented 5-step bring-up process ensures no step is skipped during service deployment. |
| **UUID** | Universally Unique Identifier | Used in hardware inventory to identify disks unambiguously, regardless of device naming changes. |
| **CI** | Continuous Integration | The `iac_gate.py` pipeline acts as a local CI gate — every playbook is automatically validated before execution. |
| **Dry-run** | Check mode (`--check --diff`) | Shows what *would* change without applying anything. Critical for safety before touching production nodes. |
| **Fail-fast** | Early exit on first error | The gate stops at the first failing stage, saving time and preventing cascading confusion. |
| **Init system** | systemd / OpenRC | The process manager that starts and supervises services. Different nodes may use different init systems. |
| **Rollback** | Reverting a deployment | The safety net — if a new service breaks something, you can revert to the last known-good state quickly. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:01 AM EST.*
