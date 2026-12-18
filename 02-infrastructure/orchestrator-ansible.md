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
| `inventory.json` | Host-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible declares vs. what is actually running.
- **`services.defined`** vs. **`services.detected`** — declared services vs. active services.

If either comparison diverges, the node is flagged `DRIFT`. If all match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state. The registry is reloaded on demand via `reload_registry()`, ensuring the control plane always reflects current infrastructure truth.

### Role Assignment Model

Roles are assigned through `profile_infra.yaml` using a slot-based model. Each slot (Control Plane, Sensory & RAG Hub, Tier-1, Tier-2) maps to a specific hostname. Services are bound to roles — for example, `raphael-router` is bound to the Sensory & RAG Hub slot, while `llama-server` inference is split between Tier-1 (fast tasks) and Tier-2 (deep reasoning).

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The workflow is:

1. **Edit** `inventory.json` or `profile_infra.yaml` to declare desired state.
2. **Run** the relevant playbook from `~/homelab-iac` on the control plane.
3. **Verify** drift status — nodes should report `SYNCED` post-run.

No automatic halt or rollback occurs. If a playbook introduces misconfiguration, the drift detector will flag `DRIFT` on the next evaluation cycle, but the system continues operating. This is a deliberate design choice: availability over automatic remediation.

### Service Bindings by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Integration with Raphael Control Plane

The `lab-runner` Python tooling sits alongside the Ansible infrastructure. It reads node configuration from the same inventory sources, builds structured status sections (including the Cluster 3-State architecture summary), and injects them into the Raphael system prompt via `build_system_prompt()`. This closes the loop: Ansible declares state → drift detector evaluates state → Raphael reasons about state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — systems that learn patterns from data to make predictions or decisions. |
| **DRIFT** | A status flag indicating that a node's declared configuration does not match its actual running state. |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: defined (desired), detected (actual), and future (planned). |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration changes on target hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, SSH keys, variables). |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:58 AM EST.*
