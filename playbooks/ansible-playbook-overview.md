# Ansible Playbook Overview

## What Is Installed and Configured

The homelab uses **Ansible** as its primary Infrastructure-as-Code (IaC) engine for provisioning and configuring nodes. The setup includes:

- **Ansible** (`ansible-playbook`, `ansible-lint`) installed at `/usr/bin/`
- **yamllint** at `/usr/bin/yamllint` for YAML style enforcement
- A **custom IaC gate** (`lab-runner/iac_gate.py`) that validates every playbook before it is allowed to run
- **Inventory files** stored under `/home/maynard/.hermes/inventories/` (e.g., `sandbox/hosts.yml`)
- **Hardware inventory** defined in `~/homelab-iac/hardware/<node>.yaml` (`hardware_inventory`)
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

An optional fourth stage, **check-diff**, can be enabled to perform a dry-run (`--check --diff`) showing exactly what would change without applying anything.

If any stage fails, the gate returns the first 25 lines of error output and blocks execution.

### Inventory Files
Inventory uses the standard Ansible YAML structure:

```
all → children → sandbox / appliance
```

Connections use **SSH** with the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. A past lesson learned: using `ansible_connection: local` at the play level caused commands to execute on the control node (`ai-master`) instead of the target — this was fixed by switching to proper SSH-based inventory.

---

## How It Is Wired Together

### Design Principles

| Principle | Detail |
|---|---|
| Hardware-agnostic playbooks | Use `ansible_facts`, `UUID=` labels, capability checks |
| Declarative over imperative | `profile_infra.yaml` defines intent |
| Single source of truth | Hardware specs live only in `hardware_inventory` |

### Capability Checks
Playbooks detect hardware features at runtime rather than assuming them. For example, GPU presence is checked with:

```bash
command -v nvidia-smi
```

This means the same playbook can safely run on a node with or without a GPU.

### Filesystem References
Disk mounts and device references use **filesystem `UUID=` labels** instead of `/dev/sdX` paths, which can shift between reboots.

### Validation Flow

```
Playbook written
  → yamllint (formatting)
  → ansible-lint (best practices)
  → ansible-playbook --syntax-check (inventory-aware)
  → [optional] --check --diff (dry run)
  → PASS → execute
  → FAIL → block + return error output
```

### Key Paths

| Path | Purpose |
|---|---|
| `/home/maynard/.hermes/inventories/` | Ansible inventories |
| `~/homelab-iac/hardware/` | Hardware inventory YAMLs |
| `/usr/bin/ansible-playbook` | Ansible binary |
| `/usr/bin/ansible-lint` | Linting binary |
| `/usr/bin/yamllint` | YAML linter binary |
| `/home/maynard/.ssh/id_ed25519_homelab` | SSH key for node access |

### Verified Working Pattern
Always invoke Ansible with the explicit inventory path:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml ...
```

This avoids accidental local execution and ensures the correct SSH credentials and host mappings are used.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:09 AM EST.*
