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

---

## How It Is Deployed and Wired Together

### Service Bring-Up SOP

Every new service follows a standardised five-step deployment flow:

1. **Select Node** — Choose the target node (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare Directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy Service** — Run the relevant Ansible playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start Service** — Ensure the service is started and enabled via the appropriate init system (systemd or OpenRC).
5. **Verify Service** — Check service status and logs to confirm it is running correctly.

### Safety and Idempotency Rules

- **Read-only checks first.** Always run `--check --diff` dry-runs before any live deployment.
- **Control plane hygiene.** The `ai-master` node is kept **stateless** (orchestration only). Inference is offloaded to compute nodes; DNS, proxy, and PXE services run on infra nodes.
- **Worker changes** are deployed exclusively via idempotent Ansible playbooks in `~/homelab-iac`.

### Post-Deployment Hygiene

After every successful deployment:

- **Git commit** all changes to the `homelab-iac` repository.
- **Update the wiki** — link the runbook in `home.md` and update the service inventory.

### Verification and Rollback

- **Health check** — Run a health check command to verify the service is functioning.
- **Logs** — Review service logs for errors or warnings.
- **Rollback** — If issues are found, roll back the deployment and troubleshoot.

---

## Lessons Learned

A known pitfall documented in `homelab-iac/docs/LESSONS.md` involves inventory path mismatches — specifically, `/home/maynard/.hermes/inventories/sandbox/hosts.yml` referencing stale or incorrect host entries (e.g., `192.168.1.99`). Always verify that inventory files reflect the current network topology before running playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:53 PM EST.*
