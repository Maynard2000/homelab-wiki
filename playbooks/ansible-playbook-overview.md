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
3. **syntax-check** — Invokes `ansible-playbook --syntax-check` against the live inventory to confirm variable resolution and role references are valid.
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` for a dry-run that shows exactly what would change without applying anything.

If any stage returns a non-zero exit code, the gate halts and prints the first 25 lines of output so you can diagnose the failure immediately.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook. These are the actual execution units — they install packages, render config files, manage systemd units, and wire services together. Playbooks pull hardware facts from the hardware inventory and role assignments from `profile_infra.yaml`.

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a strict sequence:

1. **Select the target node** (e.g., `orin`, `appliance`, `worker-01`) based on workload requirements.
2. **Prepare the directory** — create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — run the corresponding playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start and enable** — ensure the service is running under the appropriate init system (systemd or OpenRC).
5. **Verify** — check service status and logs to confirm healthy operation.

### Verification and Rollback

- **Health check:** Run a service-specific health check command.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues arise, revert the deployment and troubleshoot before retrying.

### Post-Deployment Hygiene

After a successful deployment:

- **Git commit** all changes to the `homelab-iac` repository.
- **Update the wiki** — link the runbook in `home.md` and update the services page.

### Data Flow Summary

```
profile_infra.yaml  ──►  role assignments per node
hardware/*.yaml     ──►  hardware facts (CPU, GPU, disks)
                              │
                              ▼
              ~/homelab-iac/playbooks/<service>.yml
                              │
                              ▼
                    iac_gate.py (validate)
                              │
                              ▼
                  ansible-playbook execution
                              │
                              ▼
              target node: /opt/<service> + systemd unit
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is defined in version-controlled YAML — no manual server config. Ansible is the IaC engine. |
| **YAML** | YAML Ain't Markup Language | The configuration format used for playbooks, inventories, and hardware specs. Human-readable but whitespace-sensitive. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for bringing up a new service safely. |
| **UUID** | Universally Unique Identifier | Used in hardware inventory to identify disks unambiguously, even if device names change on reboot. |
| **GPU** | Graphics Processing Unit | Declared in hardware inventory; playbooks reference it for AI/ML workloads on capable nodes. |
| **CPU** | Central Processing Unit | Hardware spec tracked per node to inform scheduling and role assignment. |
| **CI** | Continuous Integration | The `iac_gate.py` acts as a local CI gate — every playbook change is validated before it can run. |
| **Dry-run** | Check + Diff mode | `ansible-playbook --check --diff` shows proposed changes without applying them, preventing accidental misconfigurations. |
| **Fail-fast** | Early exit on first error | The validation pipeline stops at the first failing check, saving time and making diagnosis clearer. |
| **systemd** | System Daemon | The init system on most homelab nodes; playbooks create and enable systemd units for each service. |
| **OpenRC** | Open Run Control | An alternative init system used on some nodes (e.g., Alpine-based appliances) where systemd is not available. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:30 AM EST.*
