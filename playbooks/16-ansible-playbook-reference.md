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

### `host_vars` Override Trap

A stale file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` once overrode the correct `hosts.yml` configuration. Ansible's variable precedence means `host_vars` files take priority over inventory group definitions. **Lesson learned:** if a playbook appears to run on the wrong host, check for stray `host_vars` overrides first.

### SSH & Privilege Escalation

Passwordless SSH is established by deploying the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` to `maynard@192.168.1.99` (and `appliance-pi`) via `ssh-copy-id`. Passwordless `sudo` is configured on both targets, allowing Ansible tasks to escalate privileges without interactive prompts. Both nodes now connect cleanly and execute Docker/Ansible tasks without authentication friction.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` and serves as the container runtime for prototyping services. A known constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping (e.g., `-p 8080:80`) will fail with `address already in use`. Choose alternative host ports when deploying containers.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **verified mutating tool** that performs an immutable overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence in the harness, meaning the LLM agent must explicitly confirm before execution. This protects the sandbox from accidental destructive resets during automated operations.

### IaC Gate (`iac_gate.py`)

The file `lab-runner/iac_gate.py` acts as a validation layer for infrastructure changes. It imports `call_harness_llm` and uses subprocess calls to validate Ansible operations before they execute, providing a safety gate between the AI agent and live infrastructure mutations.

---

## 3. How It Is Deployed & Wired Together

### Directory Layout

```
/home/maynard/.hermes/
├── inventories/
│   └── sandbox/
│       ├── hosts.yml          # Inventory (group structure)
│       └── host_vars/         # ⚠️ Check for stale overrides
├── playbooks/
│   └── deploy-gpt-sovits.yml  # Example playbook
/home/maynard/.ssh/
└── id_ed25519_homelab         # SSH private key
lab-runner/
├── iac_gate.py                # IaC validation gate
└── tools/
    └── reset_sandbox.py       # Mutating tool (overlayroot reset)
```

### Deployment Flow

1. **Control node** (`ai-master` `192.168.1.102`) initiates an Ansible playbook run.
2. Ansible reads `hosts.yml`, resolves the target group (`sandbox` or `appliance`), and connects via SSH using the `id_ed25519_homelab` key.
3. Tasks execute on the remote node with `sudo` privileges (no password prompt).
4. For container deployments, Docker commands run on `sandbox-pi`, respecting the reserved port `8080`.
5. The `iac_gate.py` script can validate operations before execution, and the harness enforces confirmation fences on mutating tools like `reset_sandbox`.

### Connectivity Verification

Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) are confirmed reachable over passwordless SSH. Docker and Ansible task execution are verified working on both nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire Ansible setup treats server configuration as version-controlled code, enabling repeatable, auditable deployments. |
| **SSH** | Secure Shell | The protocol used for passwordless remote access to both Pi nodes; all Ansible tasks depend on it. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories and playbooks; its indentation sensitivity is a common source of bugs. |
| **Docker** | — (brand name) | Container runtime on `sandbox-pi`; enables isolated service deployment without polluting the host OS. |
| **IaC Gate** | Infrastructure-as-Code Gate | A validation layer (`iac_gate.py`) that checks infrastructure changes before execution, preventing unsafe mutations. |
| **Overlayroot** | — | A read-only root filesystem technique; `reset_sandbox` uses it to restore `sandbox-pi` to a known-good state. |
| **`host_vars`** | Host Variables | Ansible's per-host variable override mechanism; highest precedence, making stale files a dangerous trap. |
| **`ssh-copy-id`** | SSH Copy Identity | The command that deploys public keys to remote hosts, enabling passwordless authentication. |
| **`sudo`** | SuperUser DO | Privilege escalation command; passwordless `sudo` on both targets allows Ansible to perform admin tasks unattended. |
| **Port binding** | — | Mapping a container's internal port to a host port; conflicts (like `8080` already

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:39 PM EST.*
