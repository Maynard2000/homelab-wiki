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

### Core Repository Structure

The `homelab-iac` repository contains the Ansible playbooks, inventory definitions, and infrastructure profiles that govern all provisioning. Key components include:

| Component | Location | Purpose |
|:---|:---|:---|
| Playbooks | `~/homelab-iac` | Orchestration logic for all nodes |
| Inventory | `inventory.json` | Hostname-to-IP mapping, connection details |
| Infra Profile | `profile_infra.yaml` | Role slots, service assignments, profiles |
| Architecture Docs | `ARCHITECTURE.md` | Canonical reference for node roles |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three states:

1. **Defined Roles** — what the infrastructure profile declares a node *should* be running.
2. **Detected Roles** — what the node is *actually* running at inspection time.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection logic (implemented in `lab-runner/tools/__init__.py`) compares defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a structured status report per node:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This mechanism feeds into the Raphael system prompt builder, giving the AI assistant real-time awareness of cluster state without requiring manual status checks.

### Dynamic Variable Resolution

All node references in playbooks use inventory variable syntax rather than hardcoded values:

- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current IP at runtime.
- Role and service assignments in `profile_infra.yaml` drive which playbooks and tasks apply to each node.

This eliminates stale references and makes the system resilient to IP changes, node replacements, or role reassignments.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Execution Model

Ansible runs exclusively from `ai-master`. The controller pushes playbooks to target nodes based on their assigned roles in `profile_infra.yaml`. Execution is **never automatic** — all changes require explicit playbook approval, preventing unintended state changes across the cluster.

### Deployment Flow

1. **Inventory Resolution** — `inventory.json` is loaded, mapping each hostname to its current IP and SSH connection parameters.
2. **Profile Matching** — `profile_infra.yaml` is parsed to determine which roles and services each node should carry.
3. **Drift Check** — The 3-state comparison runs, flagging any `DRIFT` nodes for review.
4. **Playbook Execution** — Approved playbooks are dispatched to target nodes, applying configuration, installing services, or updating role assignments.

### Integration with Raphael Control Plane

The drift detection output feeds directly into the Raphael system prompt via `build_system_prompt()` in `lab-runner/tools/__init__.py`. This means the AI assistant always has current cluster topology awareness — knowing which nodes are synced, which have drifted, and what future roles are planned. The registry reload (`reload_registry()`) ensures tool definitions stay current with the infrastructure state.

### Safety Guarantees

- **No automatic halt** — the system never stops itself; all interventions are human-approved.
- **Stateless controller** — `ai-master` does not accumulate workload state, making it safe to rebuild or replace.
- **Dynamic resolution** — IP and role changes propagate through inventory and profile files without manual playbook edits.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using declarative YAML playbooks. Runs from a control node over SSH. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — the field of training models to make predictions or decisions from data. |
| **SSH** | Secure Shell — the protocol used for encrypted remote communication between the Ansible controller and target nodes. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for Ansible playbooks and configuration files. |
| **Drift** | A state mismatch between what infrastructure *should* be (defined) and what it *is* (detected). |
| **SYNCED** | Status indicating defined and detected states match — no action needed. |
| **3-State Model** | The architecture pattern tracking defined roles, detected roles, and future roles per node to manage infrastructure lifecycle. |
| **Control Plane** | The node responsible for orchestration and management rather than workload execution. |
| **Inventory** | The mapping of hostnames to connection details (IPs, ports, credentials) used by Ansible to reach target nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:16 AM EST.*
