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

If any stage returns a non-zero exit code, the gate halts and returns the first 25 lines of output from the failing stage. This prevents broken playbooks from ever touching a live node.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. These are the executable Ansible scripts that actually configure nodes — installing packages, writing config files, managing systemd units, and so on.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a clear sequence:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`).
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is started and enabled using the appropriate init system (systemd or OpenRC).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Post-Deployment Hygiene

After a successful deployment:

- **Git commit** the changes to the `homelab-iac` repository.
- **Update the wiki** — Link the runbook in `home.md` and update the services documentation.

### Verification and Rollback

- **Health check** — Run a health check command to verify the service is functioning.
- **Logs** — Review service logs for errors or warnings.
- **Rollback** — If issues are found, roll back the deployment and troubleshoot.

### Data Flow Summary

```
profile_infra.yaml  ──declares──▶  which roles/services per node
hardware/*.yaml     ──supplies──▶  hardware specs (CPU, GPU, disks)
         │                                │
         ▼                                ▼
   playbooks/<service>.yml  ◀──reads from──┘
         │
         ▼
   iac_gate.py  ──validates──▶  yamllint → ansible-lint → syntax-check → check-diff
         │
         ▼ (all pass)
   ansible-playbook  ──executes──▶  target node
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | Ansible playbooks *are* IaC — all node configuration is declarative, version-controlled, and reproducible. |
| **YAML** | YAML Ain't Markup Language | The config format for inventories, hardware specs, and playbooks. yamllint enforces consistency. |
| **SOP** | Standard Operating Procedure | The service bring-up process follows a documented SOP to ensure nothing is skipped. |
| **UUID** | Universally Unique Identifier | Disk UUIDs in hardware inventory files ensure playbooks mount the correct drives even if device names change. |
| **CI** | Continuous Integration | The `iac_gate.py` pipeline acts as a local CI gate — every playbook is linted and syntax-checked before execution. |
| **GPU** | Graphics Processing Unit | Hardware inventory files track GPU specs so playbooks can configure CUDA or display roles correctly. |
| **CPU** | Central Processing Unit | Tracked in hardware inventory to tailor playbooks (e.g., worker nodes vs. edge appliances). |
| **OpenRC** | OpenRC Init System | An alternative init system to systemd; some nodes use it, so playbooks must handle both. |
| **systemd** | Systemd Init System | The primary service manager on most homelab nodes; playbooks create and enable systemd units. |
| **Lint** | Linting (static analysis) | Automated code-quality checks. yamllint and ansible-lint catch formatting and best-practice issues before runtime. |
| **Diff** | Difference | The `--diff` flag in check mode shows exactly what would change, enabling safe review before applying. |
| **RAG** | Retrieval-Augmented Generation | Referenced in recent commits — `sync_rag` keeps the knowledge base current with playbook and wiki changes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:45 AM EST.*
