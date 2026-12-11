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

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node.

A stale `host_vars/sandbox-pi.yml` override file once caused the same problem — it silently overrode `hosts.yml` and forced local execution. That file has been removed. The verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run this ping check before executing any new staging playbook.

### SSH Key & Passwordless Access

The Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab` is the sole authentication mechanism for Ansible-to-target communication. The public key is installed on both `sandbox-pi` and `appliance-pi` via `ssh-copy-id`. Both nodes have passwordless `sudo` configured, which Ansible requires for privileged tasks (package installs, Docker daemon management, service restarts).

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and serves as the container runtime for prototyping services before promoting them to `appliance-pi`. A known constraint: port `8080` is occupied by a `python3` service on the host, so any container that needs an HTTP endpoint must map to a different host port (e.g., `8081`, `9090`).

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. Each playbook is a YAML file that declares a target host group, a sequence of tasks, and any variables needed. The `iac_gate.py` module in `lab-runner/` can invoke Ansible playbooks programmatically, acting as a gate between the harness state machine and the infrastructure layer.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **mutating tool** — it performs an overlayroot reset on `sandbox-pi`, returning it to a known-good base state. It is gated behind a confirmation fence in the harness policy (`harness_policy.MUTATING_TOOLS`), meaning the 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) must explicitly approve it before execution.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

```
ai-master (192.168.1.102)
  │
  ├─ hosts.yml inventory ──► sandbox-pi (192.168.1.99)
  │                           └─ Docker, overlayroot
  │
  └─ hosts.yml inventory ──► appliance-pi (192.168.1.167)
                              └─ Alpine/OpenRC, production services
```

All Ansible execution originates from `ai-master`. The control node SSH-es into targets using the `id_ed25519_homelab` key. There is no agent installed on targets — Ansible uses raw SSH + Python (or busybox sh on Alpine).

### Inventory Structure

The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` follows this hierarchy:

- `all` → `children` → `sandbox` (contains `sandbox-pi`) and `appliance` (contains `appliance-pi`)
- Connection variables (`ansible_user`, `ansible_ssh_private_key_file`) are set at the group level, not per-host.
- No `host_vars/` directory overrides exist — this was a deliberate cleanup after the `ansible_connection: local` incident.

### Harness Integration

The `lab-runner/iac_gate.py` module bridges the harness LLM state machine and Ansible. When the harness decides an infrastructure change is needed, it routes through the 4-phase state machine:

1. **PLAN** — LLM proposes a playbook or task.
2. **VALIDATE** — `iac_gate.py` checks the proposal against safety rules (e.g., mutating tools require confirmation).
3. **EXECUTE** — Ansible runs the playbook against the target inventory.
4. **UPDATE_STATE** — Results are logged; ticket dedup and max-seq IDs prevent duplicate actions.

### Key Ports & Constraints

- **`sandbox-pi` (`192.168.1.99`)**: Port `8080` is taken by a host-level `python3` service. Container port mappings must use alternatives.
- **SSH (port 22)**: Standard on both targets; the only ingress path for Ansible.
- **Docker API**: Accessed locally on `sandbox-pi`; not exposed externally.

### Recent Hardening Changes

Recent commits have tightened the deployment pipeline:

- **2-stage stall abort** in the watchdog prevents hung Ansible runs from blocking the harness indefinitely.
- **Ticket dedup and max-seq IDs** ensure that resolved tickets are properly closed and new tickets get unique, incrementing identifiers.
- **Secret redaction** prevents sensitive values (SSH keys, tokens) from leaking into logs or ticket bodies.
- **`sync_rag` updates** now include OtterWiki document paths and sync Qdrant on every commit, keeping the RAG index current with infrastructure changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab provisioning model — Ansible playbooks declare desired state instead of manual SSH-and-hope. |
| **SSH** | Secure Shell | The transport layer Ansible uses to reach `sandbox-pi` and `appliance-pi`; no agents needed. |
| **YAML** | Yet Another Markup Language | The format for both Ansible inventory files and playbooks; indentation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:51 AM EST.*
