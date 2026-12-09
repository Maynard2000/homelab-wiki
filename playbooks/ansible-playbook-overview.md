# Ansible Playbook Overview

## What Is Installed and Configured

The homelab uses **Ansible** as its primary Infrastructure-as-Code (IaC) engine for provisioning and configuring nodes. The setup includes:

- **Ansible** (`ansible-playbook`, `ansible-lint`) installed at `/usr/bin/`
- **yamllint** at `/usr/bin/yamllint` for YAML style enforcement
- A **custom IaC gate** (`lab-runner/iac_gate.py`) that validates every playbook before execution
- **Inventory files** stored under `/home/maynard/.hermes/inventories/` (e.g., `sandbox/hosts.yml`)
- **Hardware inventory** defined in `~/homelab-iac/hardware/<node>.yaml`
- **Role/service definitions** declared in `profile_infra.yaml`

---

## What Each Component Does

### `profile_infra.yaml`
The **declarative role manifest**. It lists which roles and services each node should run. It is intentionally kept high-level — it says *what* a node should be, not *how* to build it.

### `hardware_inventory` (`~/homelab-iac/hardware/<node>.yaml`)
The **sole source of truth for hardware specs** (CPU, GPU, disk UUIDs, etc.). Playbooks read from this rather than hard-coding hardware details, keeping them portable across nodes.

### `iac_gate.py` — The Validation Pipeline
Every playbook must pass a **three-stage gate** before execution:

1. **yamllint** — Enforces YAML formatting (max line length 140 characters).
2. **ansible-lint** — Runs community best-practice checks on the playbook structure.
3. **syntax-check** — Runs `ansible-playbook --syntax-check` against the live inventory to confirm variable resolution and task validity.

An optional fourth stage, **check-diff**, can be enabled to perform a dry-run (`--check --diff`) showing exactly what would change without applying anything. If any stage fails, the playbook is blocked.

### Inventory Structure (`sandbox/hosts.yml`)
The inventory uses a standard YAML hierarchy:

```
all → children → sandbox / appliance
```

Connections use **SSH** with the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. A known pitfall (documented in `LESSONS.md`) was using play-level list syntax with `ansible_connection: local`, which risked executing tasks locally on `ai-master` instead of SSH-ing to the target node. The fix was converting to the standard group-based structure.

---

## Service Bring-Up SOP

When deploying a new service via Ansible, the standard operating procedure is:

1. **Select the target node** (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy** — Run the relevant playbook from `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable** — Ensure the service is started and enabled via **systemd** or **OpenRC**.
5. **Verify** — Check service status and logs.

### Verification & Rollback

- **Health check** — Run a health check command to confirm the service is functioning.
- **Logs** — Review service logs for errors or warnings.
- **Rollback** — If issues arise, roll back the deployment and troubleshoot.

### Post-Deployment Hygiene

- **Git commit** all changes to the `homelab-iac` repository.
- **Update wiki** — Link the runbook in `home.md` and update the service inventory.

---

## Known Pitfalls & Lessons

| Node | Issue |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | Port `8080` already in use by a `python3` service |
| `ai-master` | `ansible_connection: local` caused unintended local execution |

**Key takeaways:**

- Always run a **ping test** before executing new playbooks:
  ```
  ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
  ```
- Check for **port conflicts** before binding container ports on `sandbox-pi`.
- Use the **standard inventory group structure** — never play-level list syntax with `local` connection.

---

## How It All Wires Together

1. **Author** a playbook in `~/homelab-iac/playbooks/`.
2. **Validate** — `iac_gate.py` runs yamllint → ansible-lint → syntax-check.
3. **Inventory** — Playbooks reference hosts via `/home/maynard/.hermes/inventories/`.
4. **Hardware** — Node-specific specs are pulled from `~/homelab-iac/hardware/<node>.yaml`.
5. **Execute** — `ansible-playbook` runs against the target node over SSH.
6. **Verify & commit** — Health-check the service, then commit to `homelab-iac`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:00 AM EST.*
