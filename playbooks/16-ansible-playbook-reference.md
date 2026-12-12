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

### Host Variables & Override Pitfalls

A stale `host_vars` file (e.g., `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local`) can silently override the inventory's SSH settings. This was a documented incident: playbooks intended for `sandbox-pi` (`192.168.1.99`) ran locally on `ai-master` (`192.168.1.102`) because of this override. The fix was to remove the stale `host_vars` file and re-deploy the SSH public key via `ssh-copy-id`.

### SSH Key Deployment

The Ed25519 key pair at `/home/maynard/.ssh/id_ed25519_homelab` is the sole authentication mechanism for Ansible-to-target communication. Both `sandbox-pi` and `appliance-pi` accept this key for passwordless SSH and passwordless `sudo`, enabling fully automated playbook runs without interactive prompts.

### Docker on `sandbox-pi`

Docker is active on `sandbox-pi` (`192.168.1.99`) and is the deployment mechanism for containerized services. A known constraint: **port `8080` is already bound** by a `python3` process on `0.0.0.0:8080`. Any container port mapping targeting host port `8080` will fail with `address already in use`. Plan container ports accordingly.

### `reset_sandbox` Tool

Located at `lab-runner/tools/reset_sandbox.py`, this is a **mutating tool** that performs an immutable overlayroot reset on `sandbox-pi`. It is gated behind a confirmation fence — meaning the harness must explicitly verify the action before execution. This protects against accidental destructive resets during automated workflows.

### IaC Gate (`lab-runner/iac_gate.py`)

The `iac_gate.py` module acts as a validation layer between the harness LLM and Ansible execution. It imports `call_harness_llm` from `harness_client_example` and uses `subprocess` to interact with the infrastructure. This gate ensures that playbook executions are vetted before they touch live nodes.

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
  │              └── Docker, overlayroot, python3:8080
  │
  └── SSH ──► appliance-pi (192.168.1.167)
                 └── Alpine Linux, OpenRC
```

### Deployment Sequence

1. **Inventory validation** — Confirm `hosts.yml` uses the correct YAML group structure (`all → children → sandbox / appliance`) with no stale `host_vars` overrides.
2. **Connectivity ping** — Run `ansible -m ping` against the target group to verify SSH reachability.
3. **Playbook execution** — Invoke the target playbook (e.g., `deploy-gpt-sovits.yml`) via `ansible-playbook -i <inventory> <playbook>`.
4. **IaC gate check** — For harness-initiated runs, `iac_gate.py` validates the action before subprocess execution.
5. **Post-deploy verification** — Confirm services are running and ports are bound as expected.

### Key Configuration Rules

- **Never use `ansible_connection: local`** in inventory or host_vars unless explicitly targeting the control node.
- **Avoid port `8080`** on `sandbox-pi` for container mappings — it is occupied.
- **Always verify inventory structure** after any change to prevent silent local-execution fallback.
- **Mutating tools** (like `reset_sandbox`) require confirmation fences and are never auto-executed without harness approval.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab provisioning model — Ansible playbooks define infrastructure declaratively rather than manual setup. |
| **SSH** | Secure Shell | The transport protocol Ansible uses to reach remote nodes; passwordless key-based SSH enables automation. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories and playbooks; structure errors (like list vs. dict syntax) cause silent failures. |
| **Docker** | — (container platform) | Runtime on `sandbox-pi` for deploying containerized services; port conflicts are a known constraint. |
| **Ed25519** | — (Elliptic curve signature algorithm) | The key type used for SSH authentication; chosen for speed and security over RSA. |
| **IaC Gate** | Infrastructure-as-Code Gate | The `iac_gate.py` validation layer that vets playbook actions before execution, preventing unauthorized mutations. |
| **Overlayroot** | — (read-only root filesystem overlay) | The immutable filesystem mechanism on `sandbox-pi`; `reset_sandbox` reverts changes by resetting this overlay. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:08 AM EST.*
