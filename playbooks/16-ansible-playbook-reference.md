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

**Verified working structure:**

```yaml
all:
  children:
    sandbox:
      hosts:
        sandbox-pi:
          ansible_host: 192.168.1.99
          ansible_user: maynard
          ansible_ssh_private_key_file: /home/maynard/.ssh/id_ed25519_homelab
    appliance:
      hosts:
        appliance-pi:
          ansible_host: 192.168.1.167
          ansible_user: maynard
          ansible_ssh_private_key_file: /home/maynard/.ssh/id_ed25519_homelab
```

**Pre-flight check (always run before a new playbook):**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Host Variables & Override Pitfalls

A stale `host_vars/sandbox-pi.yml` file containing `ansible_connection: local` was discovered overriding `hosts.yml` and causing playbooks to execute locally on `ai-master` (`192.168.1.102`) instead of SSH-ing to `sandbox-pi` (`192.168.1.99`). The fix was to remove the stale override file entirely.

**Lesson:** Always audit `/home/maynard/.hermes/inventories/sandbox/host_vars/` for leftover overrides before running playbooks.

### SSH Key Deployment

The Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab` is the sole authentication mechanism for Ansible-to-target communication. It was installed on both nodes via:

```bash
ssh-copy-id -i /home/maynard/.ssh/id_ed25519_homelab.pub maynard@192.168.1.99
ssh-copy-id -i /home/maynard/.ssh/id_ed25519_homelab.pub maynard@192.168.1.167
```

Both nodes now have passwordless `sudo` enabled, allowing Ansible tasks to escalate privileges without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and is the container runtime for prototyping services. A critical constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping must avoid this port or it will fail with `address already in use`.

### Playbook Storage & Execution

Playbooks live under `/home/maynard/.hermes/playbooks/`. The known playbook `deploy-gpt-sovits.yml` deploys a GPT-SoVITS (text-to-speech) container stack. Execution pattern:

```bash
ansible-playbook -i /home/maynard/.hermes/inventories/sandbox/hosts.yml \
  /home/maynard/.hermes/playbooks/deploy-gpt-sovits.yml
```

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **verified mutating tool** that performs an overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — the harness will not execute it without explicit approval. This protects the sandbox from accidental destructive resets during automated workflows.

### IaC Gate (`lab-runner/iac_gate.py`)

The `iac_gate.py` module acts as a safety layer between the harness LLM and Ansible execution. It imports `call_harness_llm` from `harness_client_example` and uses subprocess calls to validate and gate playbook execution, ensuring that infrastructure changes pass through a controlled pipeline.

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
  ├── SSH ──────────────► sandbox-pi (192.168.1.99)
  │                         ├── Docker runtime
  │                         ├── overlayroot (immutable FS)
  │                         └── python3 on :8080 (reserved)
  │
  └── SSH ──────────────► appliance-pi (192.168.1.167)
                            └── Alpine Linux / OpenRC
```

### Key Ports & Bindings

- **`sandbox-pi:8080`** — occupied by `python3`; do not map containers here.
- **SSH (port 22)** — standard on both targets; the only ingress path for Ansible.

### Safety & Gating

The harness uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for all mutating operations. The `reset_sandbox` tool and any playbook execution flow through `iac_gate.py`, which validates intent before allowing subprocess execution. Recent hardening commits added:

- **2-stage stall abort** — prevents hung Ansible runs from blocking the harness indefinitely.
- **Ticket dedup and max-seq IDs** — ensures `tickets.json` entries are unique and properly sequenced.
- **Secret redaction** — sensitive values (SSH keys, tokens) are stripped from logs and ticket bodies.

### RAG Sync Integration

Playbooks and documentation changes trigger `sync_rag`, which keeps the Qdrant vector store up to date. Deleted document paths are sent during incremental sync to prevent stale entries. This

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:45 PM EST.*
