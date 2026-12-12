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
4. **check-diff** *(optional)* — Runs `ansible-playbook --check --diff` to preview changes without applying them. Useful for dry-run reviews before a real deploy.

If any stage returns a non-zero exit code, the gate halts and prints the first 25 lines of output from the failing stage. This fail-fast design prevents broken playbooks from ever reaching production nodes.

### Playbooks (`~/homelab-iac/playbooks/<service>.yml`)

Each service gets its own playbook file. A playbook is an ordered list of tasks that Ansible executes on target nodes — installing packages, templating config files, managing systemd units, and so on. Playbooks reference roles and variables from `profile_infra.yaml` and hardware specs from the hardware inventory, keeping them DRY (Don't Repeat Yourself).

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

The standard operating procedure for deploying a new service follows a clear sequence:

1. **Select the target node** — Choose the appropriate node (e.g., `orin`, `appliance`, `worker-01`) based on workload requirements.
2. **Prepare directory** — Create the service directory on the selected node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the relevant playbook (`~/homelab-iac/playbooks/<service>.yml`) against the target inventory.
4. **Start and enable** — Ensure the service is started and enabled using the appropriate init system (systemd or OpenRC).
5. **Verify** — Check service status and logs to confirm it is running correctly.

### Post-Deployment Hygiene

After a successful deploy:

- **Git commit** — Commit all changes to the `homelab-iac` repository so the desired state is version-controlled.
- **Update wiki** — Link the runbook in `home.md` and update the services documentation.

### Verification and Rollback

If issues are found post-deploy:

- **Health check** — Run a health check command to verify the service is functioning.
- **Logs** — Review service logs for errors or warnings.
- **Rollback** — If issues persist, roll back the deployment and troubleshoot before retrying.

### Data Flow Summary

```
profile_infra.yaml ──► declares roles per node
hardware/*.yaml   ──► provides specs (CPU, GPU, disks)
        │
        ▼
  playbooks/<service>.yml ──► references roles + hardware vars
        │
        ▼
    iac_gate.py ──► yamllint → ansible-lint → syntax-check → [check-diff]
        │
        ▼
  ansible-playbook ──► executes against inventory hosts
        │
        ▼
  Target node ──► systemd/OpenRC service running
```

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | Ansible playbooks *are* IaC — they let you define, version, and reproduce entire server configurations from code instead of clicking through GUIs. |
| **YAML** | YAML Ain't Markup Language | The human-readable format used for every config file in the homelab (playbooks, inventories, hardware specs). yamllint enforces consistency. |
| **SOP** | Standard Operating Procedure | The documented step-by-step process for bringing up a new service, ensuring nothing is skipped. |
| **DRY** | Don't Repeat Yourself | The design principle behind separating hardware specs and role manifests from playbooks — change one file, not twenty. |
| **UUID** | Universally Unique Identifier | Used in hardware inventory files to identify disks unambiguously, so playbooks don't break if device names (`/dev/sda` vs `/dev/sdb`) shift. |
| **Dry Run** | `--check --diff` mode | Ansible's preview mode — shows what *would* change without actually changing anything. The IaC gate can optionally run this as a final safety check. |
| **Fail-Fast** | — | The gate's design philosophy: stop at the first error rather than running all checks. Saves time and prevents cascading confusion. |
| **Init System** | — | The process manager that starts/stops services at boot. The homelab uses **systemd** on most nodes and **OpenRC** on lighter ones. |
| **Lint** | — | Automated code/style checking. `yamllint` checks formatting; `ansible-lint` checks Ansible-specific best practices (naming, idempotency, etc.). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:43 AM EST.*
