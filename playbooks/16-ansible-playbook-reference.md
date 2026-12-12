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

### SSH & Authentication

Passwordless SSH is established using the dedicated Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab`. The public key is pushed to both targets with `ssh-copy-id`. Passwordless `sudo` is configured on both nodes, allowing Ansible to execute privileged tasks without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services. A critical constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping targeting host port `8080` will fail with `address already in use`. Plan container ports accordingly.

### Playbook Storage

Playbooks live under `/home/maynard/.hermes/playbooks/`. The naming convention is descriptive (e.g., `deploy-gpt-sovits.yml`). These are invoked from the control node and target groups defined in the inventory.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **verified mutating tool** that performs an overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — the harness will not execute it without explicit approval. This protects the sandbox from accidental destructive resets.

### IaC Gate (`iac_gate.py`)

The `lab-runner/iac_gate.py` module acts as a validation layer for infrastructure changes. It imports `subprocess` and `Path`, and interfaces with the harness LLM via `harness_client_example.call_harness_llm`. It uses regex-based checks (`import re`) to validate playbook or inventory changes before they are applied, forming a safety gate between the LLM's intent and actual infrastructure mutation.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

1. **Control node** (`ai-master` / `192.168.1.102`) holds the inventory, playbooks, and SSH keys.
2. **Inventory** (`hosts.yml`) defines host groups (`sandbox`, `appliance`) with their IPs and SSH connection parameters.
3. **Playbooks** are executed from the control node, targeting groups or individual hosts.
4. **SSH** carries all traffic — no agent-based architecture. The Ed25519 key authenticates every connection.
5. **Docker** runs on `sandbox-pi` for containerized workloads; `appliance-pi` uses Alpine/OpenRC for native services.

### Data Flow Diagram (Textual)

```
ai-master (192.168.1.102)
  ├── /home/maynard/.hermes/inventories/sandbox/hosts.yml
  ├── /home/maynard/.hermes/playbooks/*.yml
  ├── /home/maynard/.ssh/id_ed25519_homelab
  │
  ├──SSH──▶ sandbox-pi (192.168.1.99)
  │            ├── Docker (containers)
  │            ├── python3 on 0.0.0.0:8080 (reserved)
  │            └── overlayroot (reset_sandbox target)
  │
  └──SSH──▶ appliance-pi (192.168.1.167)
               └── Alpine Linux / OpenRC services
```

### Lessons Learned (Operational Pitfalls)

- **Stale `host_vars` override:** A leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode `hosts.yml`, causing playbooks to run on `ai-master` instead of `sandbox-pi`. Fix: remove stale `host_vars` files and verify with `ansible -m ping`.
- **Play-level list syntax:** Using inline host lists in plays instead of proper inventory groups risks connection misconfiguration. Always use the YAML group hierarchy.
- **Reserved port collision:** Container port `8080` on `sandbox-pi` conflicts with an existing `python3` listener. Always check `ss -tlnp` before assigning host port mappings.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible setup — inventory, playbooks, SSH keys — is IaC. All infrastructure is declarative, version-controlled, and reproducible. |
| **SSH** | Secure Shell | The transport protocol for all remote execution. Ansible uses SSH (not agents) to reach `sandbox-pi` and `appliance-pi`. |
| **YAML** | Yet Another Markup Language | The format for inventory files and playbooks. Its indentation sensitivity is a common source of bugs. |
| **Docker** | Docker (container platform) | Container runtime on `sandbox-pi` for prototyping services in isolated environments. |
| **Ed25519** | Ed25519 (Elliptic Curve Digital Signature Algorithm) | The cryptographic algorithm for the SSH key pair — fast, secure, and the modern standard for key-based auth. |
| **IaC Gate** | Infrastructure-as-Code Gate | The `iac_gate.py` validation layer that checks playbook/inventory changes before execution,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:53 AM EST.*
