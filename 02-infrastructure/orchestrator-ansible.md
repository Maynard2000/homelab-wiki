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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against its **detected** roles and services. The comparison is straightforward:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state. The `lab-runner` registry (`REGISTRY`) is reloaded on demand via `reload_registry()`, ensuring the control plane always sees current infrastructure topology.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection, registry, prompt builder |

### Address Resolution

All node addresses use variable interpolation rather than hardcoded values. For example, `ai-master` resolves via `${INVENTORY.ai-master.ip}`. This pattern applies uniformly across all four nodes, ensuring that IP changes propagate automatically when `inventory.json` is updated.

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. Playbooks target nodes listed in `inventory.json` and apply roles defined in `profile_infra.yaml`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` (roles, services, future slots).
2. **Detect** actual state on each node via Ansible facts gathering.
3. **Compare** defined vs. detected — flag `DRIFT` or `SYNCED`.
4. **Apply** corrections only through explicit playbook approval.

### Execution Model

The system enforces a **no-automatic-halt** policy. Unlike some orchestration systems that pause on failure, the homelab provisioning layer requires human-in-the-loop approval for any playbook execution. This prevents runaway automation from destabilizing the cluster.

### Integration with Raphael Control Plane

The `lab-runner` tooling bridges Ansible state and the Raphael AI. When `build_system_prompt()` is called, it incorporates the Cluster 3-State architecture summary — including per-node drift status — into the system prompt. This means Raphael always has current infrastructure awareness when answering questions or making operational decisions.

The `only_tools` parameter allows selective tool loading, so the prompt builder can be scoped to specific capabilities when needed.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, used here for AI inference. |
| **DRIFT** | A status flag meaning a node's *defined* configuration doesn't match its *detected* actual state — something has changed unexpectedly. |
| **SYNCED** | A status flag meaning a node's defined and detected configurations match — everything is as expected. |
| **Cluster 3-State Model** | An architecture pattern tracking three dimensions per node: what roles are *defined* (intended), what's *detected* (actual), and what's *future* (planned). |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration changes on target machines. |
| **Registry** | In `lab-runner`, a dictionary mapping tool names to their metadata and descriptions, used to build AI system prompts. |
| **Variable Interpolation** | Replacing placeholders like `${INVENTORY.host.ip}` with real values at runtime, avoiding hardcoded addresses. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:16 AM EST.*
