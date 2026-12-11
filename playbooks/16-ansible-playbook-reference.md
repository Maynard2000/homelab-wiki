# Ansible Playbook Reference – Full Catalog with Variables and Usage

> **Author:** Raphael (`ai-master`) · **Scope:** Homelab IaC playbooks, inventory structure, and deployment patterns across `sandbox-pi` and `appliance-pi`.

---

## 1. What Is Installed & Configured

The homelab's Infrastructure-as-Code layer is built around **Ansible**, managed from the control node `ai-master` (`192.168.1.102`). Two target nodes are provisioned:

| Node (`IP`) | OS / Init | Role |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi (Linux) | Container prototyping & staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux (OpenRC, busybox) | Production appliance |

Key components in place:

- **Ansible inventory** at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` — standard YAML hierarchy (`all → children → sandbox / appliance`).
- **SSH key** `/home/maynard/.ssh/id_ed25519_homelab` — deployed to both targets via `ssh-copy-id`, enabling passwordless SSH and passwordless `sudo`.
- **Docker** — active on `sandbox-pi`; used for containerized service deployment.
- **Playbooks** — stored under `/home/maynard/.hermes/playbooks/` (e.g., `deploy-gpt-sovits.yml`).
- **`reset_sandbox` tool** — a verified mutating tool (`lab-runner/tools/reset_sandbox.py`) that performs an immutable overlayroot reset on the sandbox node, gated behind a confirmation fence.
- **Port `8080` on `sandbox-pi`** — reserved; a `python3` service already binds `0.0.0.0:8080`, so container port mappings must avoid it.

---

## 2. What Each Service / Component Does

### Inventory System

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where Ansible silently falls back to `ansible_connection: local` and executes tasks on the control node instead of the intended remote target.

**Verified working pattern:** Always run a connectivity check before executing any new playbook:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and key authentication before any mutating tasks fire.

### SSH Key & Passwordless Access

The Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab` is the backbone of all remote execution. The public key is pushed to both `sandbox-pi` and `appliance-pi` via `ssh-copy-id`. Both nodes have passwordless `sudo` configured, which allows Ansible to install packages, manage Docker, and modify system files without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and is the deployment mechanism for containerized services. A critical constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping targeting host port `8080` will fail with `address already in use`. Plan container ports accordingly.

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. Each playbook is a YAML file describing a sequence of tasks targeting specific inventory groups. The `deploy-gpt-sovits.yml` playbook is one example — it deploys a GPT-SoVITS voice-cloning service onto the sandbox node.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **mutating tool** registered in the harness policy. It performs an overlayroot reset on `sandbox-pi`, returning the node to a known-good immutable base state. It is gated behind a confirmation fence — the harness will not execute it without explicit approval, preventing accidental destructive resets.

### IaC Gate (`lab-runner/iac_gate.py`)

The `iac_gate.py` module acts as a safety layer between the LLM harness and Ansible execution. It imports `call_harness_llm` from `harness_client_example` and uses pattern matching (`re`) and subprocess calls to validate that proposed infrastructure changes are safe before they execute. This is part of the broader 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) that governs all mutating operations.

---

## 3. How It Is Deployed & Wired Together

### Data Flow: Control Node → Target Nodes

```
ai-master (192.168.1.102)
  │
  ├── hosts.yml (inventory)
  │     └── groups: sandbox, appliance
  │
  ├── SSH key: id_ed25519_homelab
  │     └── passwordless → sandbox-pi, appliance-pi
  │
  ├── Playbooks: ~/.hermes/playbooks/*.yml
  │     └── ansible-playbook -i hosts.yml <playbook>
  │
  └── lab-runner/
        ├── iac_gate.py (safety validation)
        └── tools/reset_sandbox.py (overlayroot reset)
```

### Inventory Structure (hosts.yml)

The inventory uses standard YAML grouping:

- **`all`** — top-level group containing all children
- **`children`** — splits into `sandbox` and `appliance`
- Each child group maps to its target node with SSH connection variables pointing to the Ed25519 key

**Critical lesson learned:** A stale `host_vars/sandbox-pi.yml` file containing `ansible_connection: local` once overrode the inventory and caused playbooks to execute on `ai-master` instead of `sandbox-pi`. Always audit `host_vars/` directories when debugging unexpected execution targets.

### Port Constraints on `sandbox-pi`

| Port | Status | Owner |
|---|---|---|
| `8080` | **Occupied** | `python3` on `0.0.0.0` |
| Other ports | Available | Container mappings OK |

When writing Docker deployment tasks, avoid binding to host port `8080`. Use alternative ports (e.g., `8081`, `9090`) for new container services.

### Harness Integration & Safety

The harness enforces a 4-phase state machine for all infrastructure changes:

1. **PLAN** — LLM proposes the Ansible task or playbook execution
2. **VALIDATE** — `iac_gate.py` checks the proposal against safety rules
3. **EXECUTE** — Ansible runs the playbook against the target node
4. **UPDATE_STATE** — Results are logged and state is updated

Mutating tools like `reset_sandbox` require explicit confirmation fences. The `harness_policy.MUTATING_TOOLS` list (synced in commit `f29edaa`) defines which tools are classified as mutating and require this extra gate.

### Ticket System Integration

The `tickets.json` system tracks issues discovered during deployments. Recent hardening (commit `dac8ccd`) added ticket deduplication, max-sequence IDs, and secret redaction to prevent sensitive data from leaking into ticket logs. Resolved tickets are now closed automatically.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible layer — playbooks, inventory, and gate scripts — treats infrastructure as version-controlled code, not manual setup. |
| **SSH** | Secure Shell | The protocol used for all remote execution from `ai-master` to target nodes. Passwordless SSH via Ed25519 keys is required for Ansible

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:54 PM EST.*
