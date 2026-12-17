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

### Core Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three states:

1. **Defined Roles** — what the configuration declares a node should be running.
2. **Detected Roles** — what is actually observed running on the node.
3. **Future Roles** — planned or upcoming role assignments.

Drift detection logic (implemented in `lab-runner/tools/__init__.py`) compares defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; if both match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt builder, giving the AI assistant real-time awareness of cluster state.

### Role Assignments Detail

| Hostname | Services / Roles |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `profile_infra.yaml` file is the authoritative source for these mappings. Role slots are defined declaratively — adding a new service to a node requires only a YAML edit, not playbook logic changes.

---

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs exclusively on `ai-master`. Playbooks in `~/homelab-iac` target remote nodes using the dynamic inventory. Key operational principles:

- **No automatic halt** — the system never stops itself. All infrastructure changes require explicit playbook approval and execution.
- **Stateless controller** — `ai-master` runs the control plane but is not a workload target. This isolates orchestration from compute.
- **Dynamic resolution** — all host addresses resolve at runtime from `inventory.json`, eliminating stale IP references.

### Playbook Repository Structure

The `homelab-iac` repository contains:

- **Playbooks** — top-level Ansible playbooks for provisioning and configuration management.
- **`inventory.json`** — the dynamic host inventory.
- **`profile_infra.yaml`** — infrastructure profile definitions including role slots and service assignments.
- **`ARCHITECTURE.md`** — canonical documentation of the cluster topology and design decisions.

### Drift Detection Integration

The drift detection tooling lives in `lab-runner/tools/__init__.py` and integrates with the Raphael system prompt builder. On each invocation, it:

1. Loads the node registry from configuration.
2. Iterates all nodes, comparing defined vs. detected roles and services.
3. Generates a `Cluster 3-State Architecture` status block.
4. Injects this block into the system prompt for AI-assisted operations.

This means Raphael always has current cluster state awareness when responding to operational queries or proposing changes.

### Wiring Summary

| Component | Location | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` (`~/homelab-iac`) | Orchestrates all provisioning |
| Inventory | `inventory.json` | Dynamic hostname/IP resolution |
| Infra profiles | `profile_infra.yaml` | Role slots & service definitions |
| Drift tooling | `lab-runner/tools/` | 3-state cluster status reporting |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration. Uses YAML-based playbooks and JSON/YAML inventories. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector store before generating a response, improving accuracy and grounding. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. Used here for shared storage on `orin-nano`. |
| **STT** | Speech-to-Text — converting spoken audio into written text. Handled by `raphael-stt` on `orin-nano`. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. Handled by `raphael-tts` on `orin-nano`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state — meaning configuration has diverged from reality. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected state — everything is as expected. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: what it's defined to be, what it's detected as, and what it's planned to become (future roles). |
| **Qdrant** | An open-source vector database used for storing and searching embeddings — the backbone of the RAG retrieval system. |
| **llama-server** | The inference server binary (from the llama.cpp project) that runs large language models on bare-metal hardware for fast local inference. |
| **Playbook** | An

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:42 AM EST.*
