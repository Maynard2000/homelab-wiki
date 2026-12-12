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
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the live inventory to confirm variable resolution and role references.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` to preview changes without applying them. Useful for dry-run reviews before a real deploy.

If any stage returns a non-zero exit code, the gate halts and prints the first 25 lines of output from the failing stage. This fail-fast design prevents broken playbooks from ever touching a live node.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. These are the actual execution units — they contain the tasks, handlers, and templates that install packages, write config files, enable systemd units, and wire services together.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a strict sequence:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`).
2. **Prepare the directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is started and enabled using the appropriate init system (systemd or OpenRC).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Verification and Rollback

After deployment, the SOP mandates:

- **Health check** — Run a health-check command to verify the service is functioning.
- **Log review** — Inspect service logs for errors or warnings.
- **Rollback** — If issues are found, roll back the deployment and troubleshoot before retrying.

### Post-Deployment Hygiene

Once a service is live:

- **Git commit** — Commit all changes to the `homelab-iac` repository.
- **Update wiki** — Link the runbook in `home.md` and update the services documentation.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  roles/services per node
hardware/*.yaml     ──supplies──▶  hardware facts (UUIDs, GPUs)
         │                                │
         ▼                                ▼
   iac_gate.py  ◀── validates ──  playbooks/<service>.yml
         │                                │
    (pass/fail)                     (ansible-playbook)
         │                                │
         ▼                                ▼
   halt on error               target nodes (orin, appliance,
                               worker-01, etc.)
```

The gate sits between authoring and execution. A playbook that fails linting or syntax checking never reaches a node. This is the core safety mechanism of the IaC pipeline.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is managed declaratively — no manual SSH-and-hope. Ansible playbooks *are* the infrastructure. |
| **YAML** | Yet Another Markup Language | The config format for Ansible playbooks, inventories, and hardware specs. yamllint enforces consistency. |
| **SOP** | Standard Operating Procedure | The service bring-up SOP ensures every deploy follows the same tested sequence, reducing human error. |
| **UUID** | Universally Unique Identifier | Disk identifiers stored in hardware YAML files so playbooks reference disks by stable ID, not by volatile device names like `/dev/sda`. |
| **GPU** | Graphics Processing Unit | Hardware spec tracked in inventory files; relevant for nodes running inference or media workloads. |
| **CI** | Continuous Integration | The `iac_gate.py` acts as a local CI gate — validating before deploy, similar to how cloud CI pipelines validate before merge. |
| **dry-run** | Check-and-Diff Mode | `ansible-playbook --check --diff` previews changes without applying them, letting you review impact before committing. |
| **fail-fast** | Fail-Fast Design Pattern | The gate stops at the first failing check rather than running all checks, saving time and reducing noise. |
| **systemd** | System Daemon | The init system used on most homelab nodes to manage service lifecycle (start, stop, enable, restart). |
| **OpenRC** | Open Runtime Community | An alternative init system used on some nodes (e.g., Alpine-based containers) where systemd is not available. |
| **lint** | Lint (linting) | Automated static analysis of code/config for style errors and best-practice violations. Applied to YAML and Ansible playbooks. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:57 PM EST.*
