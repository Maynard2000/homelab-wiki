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

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where Ansible silently falls back to `ansible_connection: local` and executes tasks on the control node (`ai-master`) instead of the intended remote target.

**Verified working pattern:** Always run a connectivity check before executing any new playbook:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and key authentication before any mutating tasks fire.

### Host Variables & Override Pitfalls

A stale `host_vars` file (e.g., `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local`) can silently override the inventory's SSH settings. This was a documented incident: playbooks intended for `sandbox-pi` (`192.168.1.99`) ran locally on `ai-master` (`192.168.1.102`) because the `host_vars` override took precedence. The fix was removing the stale override file and ensuring `ssh-copy-id` was run against the correct target.

### SSH Key Deployment

The Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab` is the sole authentication mechanism for Ansible-to-target communication. Both `sandbox-pi` and `appliance-pi` accept this key for passwordless SSH and passwordless `sudo`, enabling fully automated playbook runs without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and is the deployment mechanism for containerized services. A known constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping targeting host port `8080` will fail with `address already in use`. Plan container port assignments accordingly.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **verified mutating tool** that performs an overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — meaning the harness will not execute it without explicit approval. This protects the sandbox from accidental destructive resets during automated playbook runs.

### Playbook Storage

Playbooks live under `/home/maynard/.hermes/playbooks/`. The example `deploy-gpt-sovits.yml` indicates GPT-SoVITS (a voice cloning/TTS service) deployment is part of the catalog. Each playbook targets specific inventory groups and relies on the SSH connectivity established by the key infrastructure above.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (192.168.1.102)
  │
  ├── Ansible Control Node
  │     reads: /home/maynard/.hermes/inventories/sandbox/hosts.yml
  │     uses:  /home/maynard/.ssh/id_ed25519_homelab
  │
  ├── SSH ──► sandbox-pi (192.168.1.99)
  │             Docker engine, port 8080 reserved
  │             Playbooks: deploy containers, staging
  │
  └── SSH ──► appliance-pi (192.168.1.167)
                Alpine/OpenRC, production services
```

### Deployment Sequence

1. **Inventory validation** — `hosts.yml` defines groups (`sandbox`, `appliance`) with SSH connection variables pointing to the Ed25519 key.
2. **Connectivity check** — `ansible -m ping` confirms reachability before any playbook execution.
3. **Playbook execution** — Ansible runs tasks over SSH against the target group. Tasks use `ansible.builtin.docker_container` (or similar modules) on `sandbox-pi` for containerized deployments.
4. **Mutating tool gating** — Tools like `reset_sandbox` are classified as mutating and require confirmation fences in the harness before execution.

### Key Ports & Constraints

- **`sandbox-pi` port `8080`** — occupied by `python3` on `0.0.0.0:8080`. Do not map containers to this port.
- **SSH (port `22`)** — standard SSH on both targets, authenticated via the Ed25519 key.

### IaC Gate

The `lab-runner/iac_gate.py` module integrates with the harness LLM client (`harness_client_example.call_harness_llm`) to validate and gate infrastructure changes, ensuring playbooks and mutating tools pass safety checks before execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible setup — playbooks, inventory, variables — is IaC. It means every change is version-controlled, repeatable, and auditable. |
| **SSH** | Secure Shell | The protocol Ansible uses to connect to `sandbox-pi` and `appliance-pi`. All remote task execution flows over SSH. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventory (`hosts.yml`) and playbooks. Its indentation sensitivity is a common source of bugs. |
| **TTS** | Text-to-Speech | Referenced via `deploy-gpt-sovits.yml` — GPT-SoVITS is a TTS/voice cloning model deployed as a container on the sandbox. |
| **Ed25519** | EdDSA over Curve25519 | The elliptic-curve algorithm used for the SSH key pair. Preferred over RSA for its speed and shorter key lengths. |
| **Docker** | Docker (container platform) | The

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:22 AM EST.*
