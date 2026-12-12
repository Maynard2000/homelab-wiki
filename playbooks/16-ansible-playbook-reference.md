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

This confirms SSH reachability and correct host resolution before any mutating tasks fire.

### SSH Key & Passwordless Access

The Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab` is the sole authentication mechanism for Ansible-to-target communication. The public key was installed on both `sandbox-pi` and `appliance-pi` via `ssh-copy-id`. Both targets have passwordless `sudo` enabled, which Ansible requires for privileged tasks (package installs, Docker daemon management, service restarts).

### Docker on `sandbox-pi`

Docker is active on the sandbox node and serves as the container runtime for prototyping services. A critical constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping (e.g., `-p 8080:80`) will fail with `address already in use`. Choose an alternate host port when deploying containers.

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. Each playbook is a YAML file describing a sequence of tasks targeting specific inventory groups. The `deploy-gpt-sovits.yml` playbook is an example of a service-specific deployment playbook.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **verified mutating tool** that performs an overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — meaning the harness will not execute it without explicit approval. This protects the sandbox from accidental destructive resets.

### IaC Gate (`iac_gate.py`)

The `lab-runner/iac_gate.py` module acts as a safety layer between the harness LLM and Ansible execution. It validates playbook invocations before they run, using pattern matching and subprocess calls to ensure only approved operations proceed.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (192.168.1.102)
  └─ Ansible control node
       ├─ inventory: ~/.hermes/inventories/sandbox/hosts.yml
       ├─ playbooks: ~/.hermes/playbooks/*.yml
       ├─ SSH key:   ~/.ssh/id_ed25519_homelab
       │
       ├─→ sandbox-pi (192.168.1.99)   [SSH, Docker, port 8080 reserved]
       └─→ appliance-pi (192.168.1.167) [SSH, Alpine/OpenRC]
```

### Inventory Structure

The `hosts.yml` file uses standard YAML grouping:

- `all` → top-level group
  - `children`
    - `sandbox` → contains `sandbox-pi` (`192.168.1.99`)
    - `appliance` → contains `appliance-pi` (`192.168.1.167`)

Each host is configured with `ansible_connection: ssh` and the correct SSH key path. **Never use `ansible_connection: local`** — this was a documented failure mode that caused playbooks to execute on the control node instead of the target.

### Stale `host_vars` Override (Resolved)

A past incident involved a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local`. This silently overrode the `hosts.yml` configuration and caused playbooks to run locally on `ai-master` instead of remotely on `sandbox-pi`. The stale file was removed. **Lesson:** always audit `host_vars/` directories when debugging unexpected execution targets.

### Port Constraints on `sandbox-pi`

| Port | Status | Owner |
|---|---|---|
| `8080` | **Reserved** | `python3` on `0.0.0.0` |

When writing playbooks that deploy Docker containers on `sandbox-pi`, avoid mapping to host port `8080`. Use an alternative port (e.g., `8081`, `9090`) or check available ports first with `ss -tlnp`.

### Harness Integration

The `iac_gate.py` module and the harness 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) govern how Ansible playbooks are invoked through the AI harness. Mutating tools like `reset_sandbox` require confirmation. The gate extracts and validates playbook paths before allowing subprocess execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible setup is IaC — servers are configured declaratively via YAML, not manually. |
| **SSH** | Secure Shell | The protocol Ansible uses to connect to remote nodes. Passwordless SSH via Ed25519 keys is required. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories, playbooks, and host variables. Indentation-sensitive. |
| **Docker** | — (container runtime) | Runs containerized services on `sandbox-pi`. Port conflicts (like `8080`) are a common pitfall. |
| **IaC Gate** | Infrastructure-as-Code Gate | `iac_gate.py` validates that harness-initiated Ansible runs are safe before execution. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:32 AM EST.*
