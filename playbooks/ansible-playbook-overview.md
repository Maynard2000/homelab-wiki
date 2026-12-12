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
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the live inventory to catch variable or host-resolution errors.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` for a dry-run preview of changes without applying them.

If any stage returns a non-zero exit code, the gate halts and prints the first 25 lines of output so you can diagnose the failure immediately.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. These are the actual execution units — they contain the tasks, handlers, and role inclusions that configure a service on a target node.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a strict sequence:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`) based on workload requirements.
2. **Prepare the directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the corresponding playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start and enable** — Ensure the service is started and enabled using the appropriate init system (**systemd** or **OpenRC**).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Verification and Rollback

- **Health Check:** Run a health check command to verify the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues are found, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git Commit:** Commit all changes to the `homelab-iac` repository.
- **Update Wiki:** Link the runbook in `home.md` and update the services documentation.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  which roles/services per node
hardware/*.yaml     ──provides──▶  node-specific specs (CPU, GPU, disks)
playbooks/*.yml     ──executes──▶  tasks on target nodes
iac_gate.py         ──validates──▶  every playbook before execution
```

The IaC gate sits between authoring and execution. You write or edit a playbook, the gate validates it, and only then does it run against the inventory. This prevents broken YAML or misconfigured variables from reaching production nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is provisioned declaratively via Ansible playbooks and YAML manifests — no manual SSH-and-hope. |
| **YAML** | Yet Another Markup Language | The configuration format used for playbooks, inventories, and hardware specs. yamllint enforces consistency. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for bringing up a new service safely. |
| **GPU** | Graphics Processing Unit | Hardware spec tracked in per-node YAML files; playbooks reference it for AI/ML workloads. |
| **CPU** | Central Processing Unit | Core hardware spec defined per node in the hardware inventory. |
| **UUID** | Universally Unique Identifier | Disk identifiers stored in hardware YAML so playbooks can mount the correct drive regardless of device naming. |
| **CI** | Continuous Integration | The IaC gate acts as a local CI check — validating before deploy, similar to a pipeline gate. |
| **dry-run** | Check-and-Diff Mode | `ansible-playbook --check --diff` shows what *would* change without touching the node — a safety net before real execution. |
| **fail-fast** | Fail-Fast Pattern | The gate stops at the first failing check rather than running all checks, saving time during debugging. |
| **systemd** | System Daemon | The init system used on most homelab nodes to manage service lifecycle (start, stop, enable). |
| **OpenRC** | Open Runtime Community | An alternative init system used on some nodes (e.g., Alpine-based containers) where systemd is unavailable. |
| **manifest** | Role Manifest (`profile_infra.yaml`) | The high-level declaration of which services belong on which nodes — the "what" without the "how." |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:18 AM EST.*
