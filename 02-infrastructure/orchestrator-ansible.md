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

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-specific Ansible playbooks for each node |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (probed at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift status is computed by comparing defined vs. detected roles and services. If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This check is implemented in the `lab-runner` tooling (`tools/__init__.py`), which iterates over all nodes and produces a status line per host:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. Any change to a node's role requires editing this file and running the corresponding playbook — there is no auto-discovery that silently reassigns roles.

---

## Deployment & Wiring

### Execution Model

All provisioning changes flow through explicit Ansible playbook execution. The system enforces a **no-automatic-halt** policy: if a playbook detects a mismatch or failure, it does not freeze the cluster. Instead, it reports the drift state and waits for operator intervention.

### Workflow

1. **Edit `profile_infra.yaml`** to define the desired role/service state for a node.
2. **Update `inventory.json`** if IP addresses or connection parameters have changed.
3. **Run the relevant Ansible playbook** from `ai-master` targeting the affected node(s).
4. **Verify drift status** — the 3-state check will report `SYNCED` or `DRIFT` after execution.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables like:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These resolve at runtime from `inventory.json`, making the playbooks portable across network reconfigurations.

### Integration with Raphael Control Plane

The drift detection output is consumed by `lab-runner`'s `build_system_prompt()` function, which assembles the AI system prompt with current cluster state. This means Raphael always knows which nodes are `SYNCED` and which are `DRIFT`, enabling it to reason about infrastructure health during conversations and automated tasks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **Drift** | A state where a node's actual configuration diverges from its defined/intended configuration. |
| **SYNCED** | A state where a node's detected configuration matches its defined configuration — no drift. |
| **Cluster 3-State Model** | The provisioning pattern evaluating each node across defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials, variables). |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:26 AM EST.*
