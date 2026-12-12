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
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the live inventory to catch variable resolution and role-loading errors.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` for a dry-run that shows exactly what would change without making any modifications.

Each stage captures stdout and stderr, trims output to the first 25 lines on failure, and returns a structured pass/fail result. This means a malformed playbook is caught *before* it ever touches a production node.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. These are the actual execution units — they define tasks, handlers, and role inclusions that configure a specific service on a target node.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a strict sequence:

1. **Select the target node** — Choose from the homelab fleet (e.g., `orin`, `appliance`, `worker-01`).
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the corresponding playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is started and enabled using the node's init system (systemd or OpenRC).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Post-Deployment Hygiene

After a successful deployment:

- **Git commit** all changes to the `homelab-iac` repository.
- **Update the wiki** — Link the runbook in `home.md` and update the services index.
- **Health check** — Run a health check command to verify the service is functioning.
- **Rollback plan** — If issues are found, roll back the deployment and troubleshoot.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  which roles/services per node
hardware/*.yaml     ──provides──▶  node-specific specs (UUIDs, GPUs)
playbooks/*.yml     ──executes──▶  tasks on target nodes
iac_gate.py         ──validates──▶  every playbook before execution
inventories/        ──maps──────▶  hostnames to IPs and groups
```

The IaC gate sits as a **pre-flight check** in the workflow. A playbook cannot reach a node until it passes all four validation stages. This prevents typos, formatting issues, and syntax errors from causing partial or broken deployments.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in version-controlled YAML and playbooks rather than manually configured servers. Every change is auditable and reproducible. |
| **YAML** | Yet Another Markup Language | The configuration format used for playbooks, inventories, hardware specs, and role manifests. Human-readable but whitespace-sensitive. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for bringing up a new service, ensuring consistency across deployments. |
| **UUID** | Universally Unique Identifier | Used in hardware inventory files to uniquely identify disks and partitions, preventing mount-point mix-ups when hardware changes. |
| **GPU** | Graphics Processing Unit | Some nodes (e.g., Orin) carry GPUs; hardware inventory files track these so playbooks can configure GPU-dependent services correctly. |
| **CI** | Continuous Integration | The `iac_gate.py` validation pipeline acts as a local CI gate — playbooks are automatically checked before they can run. |
| **dry-run** | Check-and-Diff Mode | The optional `--check --diff` stage of the IaC gate shows what *would* change without making changes, enabling safe review. |
| **systemd** | System Daemon | The init system used on most homelab nodes to manage service lifecycle (start, stop, enable at boot). |
| **OpenRC** | Open Run Command | An alternative init system used on some nodes (e.g., Alpine-based appliances) where systemd is not available. |
| **fail-fast** | Fail-Fast Principle | The IaC gate stops at the first failing check rather than running all checks, saving time and reducing noise in error output. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:49 PM EST.*
