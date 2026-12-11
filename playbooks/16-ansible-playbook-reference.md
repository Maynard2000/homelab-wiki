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

**Verified working pattern:** Always run a connectivity check before executing new playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

**Stale `host_vars` trap:** A leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` once overrode `hosts.yml` and caused playbooks to run locally on `ai-master` (`192.168.1.102`) instead of SSH-ing to `sandbox-pi` (`192.168.1.99`). The fix was to remove the stale override and re-deploy the SSH public key via `ssh-copy-id`.

### SSH & Authentication

Passwordless SSH is established using the Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab`. The public key is pushed to both target nodes, and passwordless `sudo` is configured, allowing Ansible to execute privileged tasks without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services. A known constraint: **port `8080` is already occupied** by a `python3` process bound to `0.0.0.0:8080`. Any container port mapping that targets host port `8080` will fail with `address already in use`. Plan container port assignments accordingly.

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. An example is `deploy-gpt-sovits.yml`, which deploys a GPT-SoVITS container. Playbooks are invoked from the control node and target groups defined in the inventory.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **verified mutating tool** that performs an immutable overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — meaning the harness requires explicit approval before executing, preventing accidental destructive resets.

### IaC Gate (`lab-runner/iac_gate.py`)

The `iac_gate.py` module acts as a safety layer between the harness LLM and Ansible execution. It imports `call_harness_llm` from `harness_client_example` and uses `subprocess` to invoke Ansible commands, ensuring that infrastructure changes pass through validation before execution.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (192.168.1.102)
  │
  ├── Ansible Control Node
  │     ├── Inventory: ~/.hermes/inventories/sandbox/hosts.yml
  │     ├── Playbooks: ~/.hermes/playbooks/*.yml
  │     └── SSH Key:   ~/.ssh/id_ed25519_homelab
  │
  ├── SSH ──► sandbox-pi (192.168.1.99)
  │              └── Docker, overlayroot, port 8080 (python3)
  │
  └── SSH ──► appliance-pi (192.168.1.167)
                 └── Alpine Linux, OpenRC, production services
```

### Key Ports & Constraints

- **`sandbox-pi` port `8080`** — occupied by `python3` on `0.0.0.0`. Do not map containers to this port.
- **SSH (port `22`)** — used for all Ansible-to-target communication on both nodes.

### Inventory Structure

The inventory uses a standard YAML hierarchy:

```yaml
all:
  children:
    sandbox:
      hosts:
        sandbox-pi:
          ansible_host: 192.168.1.99
    appliance:
      hosts:
        appliance-pi:
          ansible_host: 192.168.1.167
```

This structure avoids the play-level list syntax that previously caused `ansible_connection: local` fallbacks.

### Pre-Flight Checklist

Before running any new playbook:

1. **Ping test** — `ansible -i .../hosts.yml sandbox -m ping` to confirm SSH connectivity.
2. **Check for stale `host_vars`** — ensure no `host_vars/` files override connection settings.
3. **Verify port availability** — confirm the target port is not already bound on `sandbox-pi`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible setup treats server configuration as version-controlled code, enabling repeatable, auditable deployments. |
| **SSH** | Secure Shell | The protocol Ansible uses to remotely execute tasks on `sandbox-pi` and `appliance-pi`. Passwordless SSH via Ed25519 keys is required for automation. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories and playbooks. Its indentation sensitivity is a common source of bugs (e.g., the `host_vars` override issue). |
| **Docker** | — (proper name) | Container runtime on `sandbox-pi` used to deploy and prototype services in isolated containers. |
| **IaC Gate** | Infrastructure-as-Code Gate | The `iac_gate.py` module that validates Ansible commands before execution, acting as a safety layer for the harness. |
| **overlayroot

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:20 AM EST.*
