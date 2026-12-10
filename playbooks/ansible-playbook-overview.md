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

The **declarative role manifest**. It lists which roles and services each node should run. It is intentionally kept high-level — it says *what* a node should be, not *how* to build it.

### Hardware Inventory (`~/homelab-iac/hardware/<node>.yaml`)

The **sole source of truth for hardware specs** (CPU, GPU, disk UUIDs, etc.). Playbooks read from this rather than hard-coding hardware details, keeping them portable across nodes.

### `iac_gate.py` — The Validation Pipeline

Every playbook must pass a **three-stage gate** before execution:

1. **yamllint** — Enforces YAML formatting (max line length 140 characters).
2. **ansible-lint** — Runs community best-practice checks on the playbook structure.
3. **syntax-check** — Runs `ansible-playbook --syntax-check` against the live inventory to confirm variable resolution and task validity.

An optional fourth stage, **check-diff**, can be enabled to perform a dry-run (`--check --diff`) showing exactly what would change without applying it.

### `reset_sandbox` — Immutable Overlayroot Reset

A **verified mutating tool** that resets a sandbox node's overlayroot to a clean state. It is gated behind the mutating-tools confirmation flow (added in commit `e79e263`). The tool:

- Passes the `homelab-iac` `inventory.ini` to identify the target node.
- Verifies the reset by checking that the **boot timestamp changes**, confirming the overlay was truly wiped and the node rebooted fresh.
- Is designed for nodes running an immutable overlayroot filesystem where manual cleanup is unreliable.

---

## How It Is Deployed and Wired Together

### Node Naming Convention

Recent commits renamed `pi4-worker-01` to **`worker-01`** across telemetry metadata, triage scripts, and inventory files. The canonical node roles are:

| Node Role | Purpose |
|-----------|---------|
| `orin` | Primary compute node |
| `appliance` | Dedicated service node |
| `worker-01` | General-purpose worker |

### Service Bring-Up SOP

Every new service follows a strict five-step deployment flow:

1. **Select the target node** — Choose the appropriate node role (`orin`, `appliance`, `worker-01`).
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — Run the playbook at `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** — Ensure the service is started via **systemd** or **OpenRC** and enabled for boot.
5. **Verify** — Check service status and logs to confirm healthy operation.

### Verification and Rollback

After deployment:

- **Health check** — Run a service-specific health check command.
- **Log review** — Inspect service logs for errors or warnings.
- **Rollback** — If issues arise, revert the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git commit** all changes to the `homelab-iac` repository.
- **Update wiki** — Link the runbook in `home.md` and update the services page.

### Inventory and Data Flow

The Ansible execution flow works as follows:

1. `iac_gate.py` validates the playbook (yamllint → ansible-lint → syntax-check).
2. On pass, `ansible-playbook` runs against the inventory at `/home/maynard/.hermes/inventories/`.
3. Playbooks reference hardware specs from `~/homelab-iac/hardware/<node>.yaml`.
4. Role assignments come from `profile_infra.yaml`.
5. Tasks execute on the target node, creating directories, copying configs, and managing systemd/OpenRC units.

### Watchdog Integration

A **180-second background hang-watchdog** is wired into task heartbeats and the ticket engine (commit `5bd72a6`), ensuring that if an Ansible task or playbook run hangs, it is detected and escalated automatically.

### Hardened Tool Execution

The `create_tool` pipeline includes **fence/think stripping and syntax retry** logic (commit `4cea7fc`), making automated tool creation more robust by cleaning malformed LLM output before execution and retrying on syntax errors.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:40 PM EST.*
