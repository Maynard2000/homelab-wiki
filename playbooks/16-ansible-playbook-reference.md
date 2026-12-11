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

**Structure:**

```
all
 └─ children
     ├─ sandbox    → sandbox-pi (192.168.1.99)
     └─ appliance  → appliance-pi (192.168.1.167)
```

**Connection method:** SSH using the dedicated key `/home/maynard/.ssh/id_ed25519_homelab`. Both targets have passwordless `sudo` and Docker access confirmed.

**Critical lesson learned:** A stale `host_vars/sandbox-pi.yml` file containing `ansible_connection: local` once overrode the inventory and caused playbooks to execute on `ai-master` instead of `sandbox-pi`. Always verify connectivity before running playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Playbooks

Playbooks live under `/home/maynard/.hermes/playbooks/`. Each playbook is a YAML file describing a sequence of tasks to execute on target groups. The known playbook catalog includes:

- **`deploy-gpt-sovits.yml`** — deploys the GPT-SoVITS voice-cloning service as a Docker container on `sandbox-pi`.

Playbooks are invoked from the control node and target groups defined in the inventory. They rely on the SSH key for authentication and require no interactive password entry.

### Docker on `sandbox-pi`

Docker is the container runtime on the sandbox node. It is used for prototyping services before promoting them to `appliance-pi`. Key constraints:

- **Port `8080` is occupied** by an existing `python3` process on `0.0.0.0:8080`. Container port mappings must avoid this port or they will fail with `address already in use`.
- The `ansible.builtin.docker_container` module is used for programmatic container management from playbooks.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **mutating tool** that performs an overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — the harness will not execute it without explicit approval. This protects the sandbox from accidental destructive resets during automated workflows.

### IaC Gate (`lab-runner/iac_gate.py`)

The IaC gate is a validation layer that intercepts Ansible-related operations. It uses `harness_client_example.call_harness_llm` to evaluate proposed infrastructure changes before execution, adding a safety check between the LLM-driven automation and the actual Ansible run.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (192.168.1.102)
  │
  ├─ Ansible control node
  │   ├─ Inventory: ~/.hermes/inventories/sandbox/hosts.yml
  │   ├─ Playbooks: ~/.hermes/playbooks/*.yml
  │   └─ SSH key:   ~/.ssh/id_ed25519_homelab
  │
  ├─ SSH ──► sandbox-pi (192.168.1.99)
  │            └─ Docker runtime, container services
  │
  └─ SSH ──► appliance-pi (192.168.1.167)
               └─ Alpine Linux, production services
```

### Deployment Pattern

1. **Author or update** a playbook in `~/.hermes/playbooks/`.
2. **Verify connectivity** with `ansible -i <inventory> <group> -m ping`.
3. **Execute** the playbook: `ansible-playbook -i <inventory> <playbook.yml>`.
4. Ansible connects via SSH (key-based auth), runs tasks on the target group, and reports results.

### Safety & Guardrails

- **Mutating tools** (like `reset_sandbox`) require confirmation before execution.
- **IaC gate** validates infrastructure changes through the harness LLM before they reach Ansible.
- **Port conflicts** on `sandbox-pi` are documented; `8080` is permanently reserved.
- **Inventory hygiene** is critical — stale `host_vars` overrides can silently redirect execution to the wrong node.

### Key File Paths

| Path | Purpose |
|---|---|
| `~/.hermes/inventories/sandbox/hosts.yml` | Inventory definition |
| `~/.hermes/playbooks/` | Playbook directory |
| `~/.ssh/id_ed25519_homelab` | SSH key for target nodes |
| `lab-runner/tools/reset_sandbox.py` | Sandbox reset tool |
| `lab-runner/iac_gate.py` | IaC validation gate |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible setup treats server configuration as version-controlled code, enabling repeatable, auditable deployments. |
| **SSH** | Secure Shell | The protocol used for passwordless remote execution from `ai-master` to both Pi nodes. |
| **YAML** | Yet Another Markup Language | The format for both Ansible inventories and playbooks — human-readable configuration files. |
| **LLM** | Large Language Model | Used by the IaC gate to validate proposed infrastructure changes before execution. |
| **ARM64** | 64-bit ARM Architecture | The CPU architecture of the Raspberry Pi nodes, which affects Docker image selection and binary compatibility. |
| **`host_vars`** | Host Variables (Ansible) | Per-host override files in Ansible; stale ones can silently redirect playbooks to the wrong node — a known

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:07 PM EST.*
