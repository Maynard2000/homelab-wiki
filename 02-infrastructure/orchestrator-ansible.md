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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against its **detected** roles and services. The logic is straightforward:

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

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state. The tool registry (`REGISTRY`) is reloaded on demand via `reload_registry()`, and the system prompt can be filtered to specific tools via the `only_tools` parameter.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection, system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Address Resolution

All node addresses use variable interpolation rather than hardcoded values. For example, `ai-master` resolves via `${INVENTORY.ai-master.ip}`, and `orin-nano` via `${INVENTORY.orin-nano.ip}`. This pattern applies uniformly across all four nodes, ensuring that IP changes only require a single update in `inventory.json`.

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs exclusively on `ai-master`. Playbooks in `~/homelab-iac` target the other three nodes (`orin-nano`, `maynard-Z170N-Gaming-5`, `agx-orin`) using the dynamic inventory. The execution philosophy is **approval-gated**: no playbook run triggers an automatic halt or rollback. Changes are applied only after explicit operator approval.

### Service Deployment by Node

| Hostname | Deployed Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Integration with Raphael

The `lab-runner` tooling bridges Ansible-managed infrastructure state into the Raphael AI context. When Raphael needs to reason about cluster health or role assignments, it reads the 3-state output generated from `profile_infra.yaml`. This creates a feedback loop: Ansible provisions nodes → `profile_infra.yaml` reflects intended state → drift detection compares intended vs. actual → Raphael receives current cluster awareness.

The `SKILLS.md` file references infrastructure profiles defined in `profile_infra.yaml`, ensuring that Raphael's skill set stays aligned with the actual provisioned capabilities of each node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. No agent software is needed on target nodes. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. Used here for shared storage. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models to recognize patterns and make predictions from data. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). Signals a mismatch needing attention. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — the node is in its expected state. |
| **3-State Model** | The Cluster 3-State Architecture: each node is tracked across three dimensions — *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **System Prompt** | The initial instruction set given to an AI model at the start of a conversation, defining its behavior, context, and available tools. |
| **Tool Registry** | A Python dictionary (`REGISTRY`) that maps tool names to their metadata and descriptions, used to dynamically build the AI's system prompt. |
| **Variable Interpolation** | Replacing placeholder variables (like `${INVENTORY.ai-master.ip}`) with actual runtime values, avoiding hardcoded addresses. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:51 AM EST.*
