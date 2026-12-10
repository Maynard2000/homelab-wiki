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

A verified mutating tool that resets a sandbox node's overlayroot filesystem back to its base image. It is gated behind the **mutating-tools confirmation gate**, meaning it requires explicit operator approval before execution. The tool passes the `homelab-iac` `inventory.ini` and verifies the reset by checking that the node's boot timestamp changes after the operation completes.

---

## How It Is Deployed and Wired Together

### Service Bring-Up Flow

Every new service follows a standardised runbook (`service-bringup-sop.md`):

1. **Select the target node** from the inventory (e.g., `orin`, `appliance`, `worker-01`).
2. **Prepare directory** — create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy via Ansible** — run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start and enable** the service using the node's init system (systemd or OpenRC).
5. **Verify** — check service status and logs to confirm it is running correctly.

### Verification and Rollback

- **Health check:** Run a health-check command to verify the service is functioning.
- **Logs:** Review service logs for errors or warnings.
- **Rollback:** If issues are found, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git commit:** Commit all changes to the `homelab-iac` repository.
- **Update wiki:** Link the runbook in `home.md` and update the services page.

### Node Naming Convention

Node names in telemetry, triage, and inventory use the **shortened form** without the board prefix. For example, `pi4-worker-01` has been renamed to `worker-01` across all metadata and inventory files.

### Inventory and Sandbox Configuration

The sandbox inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. The `homelab-iac` repository maintains its own `inventory.ini` used by tools like `reset_sandbox` for node targeting and verification.

### Task Heartbeats and Hang Detection

A **180-second background hang-watchdog** is wired into task heartbeats and the ticket engine. If a task stops sending heartbeats for 180 seconds, the watchdog flags it, preventing stuck deployments from blocking the pipeline silently.

### Tool Hardening

The `create_tool` pipeline includes **fence/think stripping and syntax retry** logic, ensuring that generated tool definitions are clean and syntactically valid before they are committed. Mutating tools like `reset_sandbox` are gated behind a confirmation step to prevent accidental execution.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:24 AM EST.*
