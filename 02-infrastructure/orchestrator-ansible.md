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

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three role dimensions:

| State | Meaning |
|:---|:---|
| `defined` | Roles declared in `profile_infra.yaml` |
| `detected` | Roles actually running on the node |
| `future` | Roles planned but not yet assigned |

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged **`DRIFT`**. When they align, the node is **`SYNCED`**. This check is performed programmatically in `lab-runner/tools/__init__.py`, which iterates over all nodes, compares role and service dictionaries, and outputs a status line per host.

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), ensuring the AI assistant always has an accurate, real-time picture of cluster state before executing any tool or recommendation.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection logic, registry, prompt builder |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — fast tactical inference versus high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG for redundancy and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **manual approval gate**: no playbook runs automatically. An operator must explicitly invoke the playbook, review the planned changes, and confirm execution. This prevents unintended state changes from propagating across the cluster.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the control plane address
- `${INVENTORY.orin-nano.ip}` resolves to the sensory hub
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` resolves to the Tier-1 GPU node
- `${INVENTORY.agx-orin.ip}` resolves to the Tier-2 GPU node

This means IP reassignments (DHCP changes, VLAN moves) only require an update to `inventory.json` — no playbook edits needed.

### Drift Detection Pipeline

1. `lab-runner/tools/__init__.py` loads the node registry via `reload_registry()`.
2. For each node, it compares `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected`.
3. Mismatches produce a `DRIFT` flag; matches produce `SYNCED`.
4. Results are formatted into a "Cluster 3-State Architecture" section.
5. This section is injected into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time cluster awareness.

### No Automatic Halt

A critical design principle: the system **never halts automatically**. If drift is detected or a configuration mismatch occurs, the system flags the state but continues operating. Remediation requires an explicit Ansible playbook run — never an automatic stop or rollback. This ensures the homelab remains available even during transitional states.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's declared (defined) configuration doesn't match what's actually running (detected). |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a knowledge base. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting audio to text and text to audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Cluster 3-State Model** | The pattern of tracking each node's `defined`, `detected`, and `future` roles to identify configuration drift. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Registry** | In this context, the Python dictionary in `lab-runner/tools/__init__.py` that maps tool names to their metadata and handlers. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:48 AM EST.*
