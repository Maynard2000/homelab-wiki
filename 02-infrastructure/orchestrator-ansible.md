# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit Ansible playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role changes.

If `defined` does not match `detected` (for either roles or services), the node is flagged as **`DRIFT`**. When they match, it is **`SYNCED`**. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. Any service addition, removal, or migration is expressed as a change to this file, then applied via playbook execution.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Edit** `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Review** the diff — no automatic execution or halt occurs.
3. **Run** the relevant playbook explicitly from the `~/homelab-iac` directory.
4. **Verify** drift status — the 3-state model confirms `SYNCED` or flags `DRIFT`.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These resolve at runtime from `inventory.json`, meaning a node's IP can change (DHCP renewal, hardware swap) without touching any playbook.

### Stateless Controller Design

The `ai-master` node runs only the Raphael control plane and the Ansible tooling. It does not host inference workloads, database instances, or media services. This keeps the controller lightweight and ensures that provisioning operations are never competing for resources with production workloads.

### Integration with Raphael

The `lab-runner` Python module loads the node registry via `reload_registry()` and builds system prompts that include live cluster state. This means Raphael always knows which nodes are `SYNCED` vs `DRIFT` and can reason about infrastructure health when answering operational questions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). |
| **SYNCED** | A state flag indicating that a node's defined and detected configurations match — no action needed. |
| **Cluster 3-State Model** | The pattern of tracking each node across three dimensions: defined roles, detected roles, and future roles. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines. |
| **DHCP** | Dynamic Host Configuration Protocol — the system that automatically assigns IP addresses to devices on a network. |
| **YAML** | Yet Another Markup Language — a human-readable data format used extensively in Ansible playbooks and configuration files. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts, written in YAML. |
| **Inventory** | The Ansible concept of a list of managed hosts and their connection variables. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:53 AM EST.*
