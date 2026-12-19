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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (probed at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection logic (implemented in `lab-runner/tools/__init__.py`) compares defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; otherwise it reports `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds into the Raphael control plane's system prompt builder, giving the AI real-time awareness of cluster state without manual intervention.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

### Dynamic Variable Resolution

All playbooks reference nodes through inventory variables rather than literal addresses. For example, `${INVENTORY.orin-nano.ip}` resolves at runtime from `inventory.json`. This eliminates stale references and makes IP reassignment a single-file change.

---

## Deployment & Wiring

### Control Plane Setup

The Ansible controller runs on `ai-master` from the working directory `~/homelab-iac`. This directory contains the playbook repository and is the sole execution point for infrastructure changes. The controller is stateless — it does not run inference workloads or persistent services beyond `raphael-web`.

### Execution Model

- **Manual approval required**: No playbook execution triggers an automatic halt. All changes to cluster state require explicit Ansible playbook invocation and approval.
- **Drift is reported, not auto-remediated**: The 3-state model surfaces discrepancies for human review before corrective playbooks are run.
- **Playbook-driven changes**: Role assignments, service deployments, and infrastructure modifications flow through version-controlled playbooks in `homelab-iac`.

### Integration with Raphael Control Plane

The `lab-runner` tooling reads cluster state (via the drift detection module) and injects it into Raphael's system prompt at build time. This means the AI assistant always has current knowledge of:

- Which nodes are `SYNCED` vs. `DRIFT`
- What roles are defined, detected, and planned
- Service-level alignment across the cluster

### Workflow Summary

1. Update `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. Run the relevant Ansible playbook from `ai-master:~/homelab-iac`.
3. Drift detection evaluates all nodes post-execution.
4. Raphael's system prompt reflects updated cluster state on next build.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The provisioning pattern evaluating each node across defined roles, detected roles, and future roles to track alignment and plan changes. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration or deployment on target hosts. |
| **Inventory** | The Ansible configuration (here `inventory.json`) listing target hosts, their addresses, and connection parameters. |
| **Control Plane** | The management layer of the cluster responsible for orchestration, coordination, and decision-making — here hosted on `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:18 AM EST.*
