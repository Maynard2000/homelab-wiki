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

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where Ansible silently runs tasks on the control node instead of the intended remote target.

**Verified working pattern:** Always run a connectivity check before executing new playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

**Critical lesson learned:** A stale `host_vars` override file (`host_vars/sandbox-pi.yml` containing `ansible_connection: local`) once caused playbooks to execute locally on `ai-master` instead of SSH-ing to `sandbox-pi`. The fix was to remove the stale override and ensure the SSH key was properly deployed.

### SSH & Authentication

Passwordless SSH is established using the dedicated key pair `id_ed25519_homelab`. Both `sandbox-pi` and `appliance-pi` accept this key, and passwordless `sudo` is configured on both targets. This allows Ansible to execute privileged tasks (Docker operations, package installs, service management) without interactive password prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services. A known constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping targeting host port `8080` will fail with `address already in use`. Plan container ports accordingly.

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. The `iac_gate.py` module in `lab-runner/` provides a programmatic gate that can invoke Ansible playbooks through the harness LLM pipeline, adding a validation layer before execution.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **mutating tool** that performs an overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — meaning the harness must explicitly approve its execution before it runs. This protects the sandbox from accidental destructive resets.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (192.168.1.102)
  ├── Ansible Control Node
  │     ├── Inventory: ~/.hermes/inventories/sandbox/hosts.yml
  │     ├── Playbooks: ~/.hermes/playbooks/*.yml
  │     └── SSH Key:   ~/.ssh/id_ed25519_homelab
  │
  ├── SSH ──► sandbox-pi (192.168.1.99)
  │              └── Docker, overlayroot, port 8080 (python3)
  │
  └── SSH ──► appliance-pi (192.168.1.167)
                 └── Alpine Linux, OpenRC services
```

### Inventory Structure

The inventory uses standard YAML grouping:

- `all` → top-level group
  - `children` → `sandbox`, `appliance`
- Each child group maps to its target host(s) with SSH connection variables pointing to `id_ed25519_homelab`.

**Do not** use play-level list syntax or set `ansible_connection: local` in inventory or `host_vars` — this causes tasks to run on the control node instead of the remote target.

### Harness Integration

The `lab-runner/iac_gate.py` module imports `call_harness_llm` from `harness_client_example` and uses `subprocess` to invoke Ansible. This creates a pipeline where:

1. The harness LLM plans infrastructure changes.
2. `iac_gate.py` validates the plan.
3. Ansible playbooks execute against the target node via SSH.
4. Results are reported back through the harness.

### Recent Commit Context

Recent commits show active hardening of the harness and tooling:

- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) — refactored for clearer separation of concerns.
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS` — ensures destructive tools like `reset_sandbox` are always gated.
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental sync to Qdrant.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible setup treats server configuration as version-controlled code, enabling repeatable, auditable deployments. |
| **SSH** | Secure Shell | The protocol used for passwordless remote execution from `ai-master` to both Pi nodes. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories and playbooks; its indentation sensitivity is a common source of bugs. |
| **Docker** | — (brand name) | Container runtime on `sandbox-pi`; enables isolated service deployment without polluting the host OS. |
| **RAG** | Retrieval-Augmented Generation | The knowledge pipeline that feeds context to the harness LLM; synced via Qdrant on every commit. |
| **LLM** | Large Language Model | The AI model behind the harness that plans and validates infrastructure changes. |
| **OS** | Operating System | Each node runs a different OS (Linux on `sandbox-pi`, Alpine on `appliance-pi`), affecting available package managers and init systems. |
| **API** | Application Programming Interface | The interface through which `iac_gate.py` communicates with the harness LLM. |
| **overlayroot** | — (Linux feature) | A read-only root filesystem mechanism; `reset_sandbox` restores `sandbox-pi` to its base overlayroot image. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:35 AM EST.*
