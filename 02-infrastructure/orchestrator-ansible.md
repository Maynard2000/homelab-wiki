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
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service assignments vs. detected service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. The drift check iterates all nodes in the inventory:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a per-node status line such as:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. Any service addition, removal, or role reassignment is made here first, then propagated via Ansible playbook execution.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the provisioning pipeline never stops itself mid-execution. If a change is needed, it must be authored, reviewed, and explicitly triggered.

### Playbook Workflow

1. **Edit `profile_infra.yaml`** to declare the desired state (new role, service change, node addition).
2. **Update `inventory.json`** if new hosts are added or IP addresses change.
3. **Run the Ansible playbook** from `ai-master` to reconcile detected state with defined state.
4. **Verify drift status** — the 3-state model confirms all nodes report `SYNCED`.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than raw IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the current IP of `ai-master`.
- `${INVENTORY.orin-nano.ip}` resolves to the current IP of `orin-nano`.

This eliminates stale-address bugs and makes node re-IPing a single-file change in `inventory.json`.

### Integration with Raphael Control Plane

The `lab-runner` tooling reads the same inventory and profile data that Ansible uses, ensuring the Raphael AI assistant's system prompt reflects the true cluster topology. The `build_system_prompt()` function assembles tool descriptions and cluster state into a context-aware prompt, keeping Raphael's operational awareness aligned with actual infrastructure state.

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
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | An architecture pattern evaluating each node across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing ordered tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials, groups). |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:28 PM EST.*
