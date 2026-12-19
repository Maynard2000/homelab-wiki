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

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the `profile_infra.yaml` declares a node *should* run.
2. **Detected Roles** — what the node is *actually* running at scan time.
3. **Future Roles** — planned or upcoming role assignments not yet active.

When `defined` and `detected` diverge — for either roles or services — the node is flagged `DRIFT`. When they match, the node reports `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory, compares their role and service dictionaries, and emits a status line per host:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift report feeds into the Raphael control plane's system prompt, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) each run `llama-server` but at different tiers — fast tactical inference versus high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller lives at `~/homelab-iac` on `ai-master`. All playbooks reference inventory variables rather than hardcoded addresses, making the repository portable and safe to clone on any control-plane-capable machine.

### Drift Detection Pipeline

The drift detection pipeline operates through the `lab-runner` tooling:

1. **Registry Load** — `reload_registry()` loads available tools and skills from the registry.
2. **Node Iteration** — the system iterates over all hosts defined in the inventory.
3. **State Comparison** — for each node, `defined` vs. `detected` roles and services are compared.
4. **Status Emission** — `DRIFT` or `SYNCED` status is appended to the architecture report.
5. **Prompt Injection** — the assembled report is injected into the Raphael system prompt via `build_system_prompt()`.

### Change Management

All infrastructure changes flow through explicit Ansible playbook execution. The system enforces a **no automatic halt** policy — meaning the provisioning layer will never autonomously stop or restart services. Any state change requires a deliberate playbook run, reviewed and approved by the operator. This prevents runaway automation from destabilizing the cluster.

### Wiring Summary

| Component | Location | Function |
|:---|:---|:---|
| Ansible playbooks | `ai-master:~/homelab-iac` | Orchestrate all node provisioning |
| Inventory | `inventory.json` | Dynamic host/IP resolution |
| Infra profiles | `profile_infra.yaml` | Role and service definitions |
| Drift tooling | `lab-runner` | 3-state comparison & reporting |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other nodes can mount them as local storage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents from a vector store before answering, improving accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings (numerical representations of text/images) for RAG. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio into written text, and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — the field of training models to recognize patterns and make predictions from data. |
| **DRIFT** | A status flag indicating a node's *declared* configuration no longer matches its *actual* running state. |
| **SYNCED** | A status flag confirming a node's declared and actual configurations are in agreement. |
| **Cluster 3-State Model** | The provisioning pattern of tracking each node's defined roles, detected roles, and future roles to surface configuration drift. |
| **Playbook** | A YAML file in Ansible that describes a set of tasks to execute on target hosts. |
| **Inventory** | The Ansible concept of a file (here `inventory.json`) listing all managed hosts and their connection parameters. |
| **Systemd** | The init system and service manager on Linux; used to define how services start, stop, and restart. |
| **IaC** | Infrastructure as Code — managing IT infrastructure through machine-readable definition files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:54 AM EST.*
