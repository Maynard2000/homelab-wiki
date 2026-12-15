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

## Configuration & Components

### Drift Detection Logic

The `lab-runner` tooling reads the cluster state and compares each node's **defined** roles and services against their **detected** counterparts. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster health. The `lab-runner` registry (`REGISTRY`) is reloaded on each invocation via `reload_registry()`, ensuring stale tool definitions don't persist.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing `profile_infra.yaml` |

### Address Resolution

Addresses are never hardcoded. Playbooks and documentation reference address variables like `${INVENTORY.ai-master.ip}`, which resolve at runtime from `inventory.json`. This means IP changes require only a single file update — no playbook edits needed.

### Raphael Control Plane Services

The `ai-master` node runs `raphael-web` as its primary service. The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt`** / **`raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation with Qdrant
- **OtterWiki** — wiki service
- **NFS** — network file sharing

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **human-in-the-loop** gate:

1. **State evaluation** — `lab-runner` reads `inventory.json` and `profile_infra.yaml` to compute current cluster state.
2. **Drift report** — nodes are tagged `SYNCED` or `DRIFT` based on defined vs. detected role/service comparison.
3. **Playbook approval** — any remediation requires explicit Ansible playbook approval. The system **never** triggers an automatic halt or rollback.
4. **Execution** — approved playbooks run from `ai-master` against target nodes using the dynamic inventory.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node type
- **`inventory.json`** — the dynamic host/IP registry
- **`profile_infra.yaml`** — infrastructure profile definitions
- **`ARCHITECTURE.md`** — living architecture documentation

### Integration with Lab Runner

The `lab-runner` Python package integrates with the provisioning layer by:

- Reading node configurations from the cluster state
- Building system prompts that include live drift status
- Exposing tools via a sorted `REGISTRY` dictionary
- Supporting selective tool loading via `only_tools` parameter

This means Raphael always has current cluster awareness when responding to operational queries.

### No Automatic Halt Policy

A critical design principle: the provisioning system **never automatically halts** services or nodes. All state changes — including emergency interventions — require explicit playbook approval. This prevents cascading failures from automated remediation and ensures the operator retains full control.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — no action needed. |
| **Cluster 3-State Model** | The pattern of tracking each node across three dimensions: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to written text, and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for AI inference workloads. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Registry** | In `lab-runner`, a Python dictionary (`REGISTRY`) that maps tool names to their metadata and descriptions, enabling dynamic tool discovery. |
| **Playbook** | An Ansible YAML file containing a list of tasks to execute on target hosts. |
| **Inventory** | The Ansible concept (here `inventory.json`) that maps logical hostnames to IP addresses and connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:36 PM EST.*
