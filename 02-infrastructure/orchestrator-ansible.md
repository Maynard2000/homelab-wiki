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

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (gathered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic lives in `lab-runner/tools/__init__.py`, where each node is assessed:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a status line per node, such as:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

The Raphael control plane ingests this output to build its system prompt context, giving the AI real-time awareness of cluster state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection logic, registry, prompt builder |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **Qdrant** — vector database
- **OtterWiki** — wiki service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` but at different tiers — `maynard` handles fast code and ops tasks, while `agx-orin` handles high-context deep reasoning with vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. All playbooks reference inventory variables rather than hardcoded addresses, making the setup portable and resilient to IP changes.

### Execution Model

- **No automatic halts.** The system never stops itself. Any infrastructure change requires explicit Ansible playbook approval before execution.
- **Dynamic resolution.** Playbooks pull host addresses from `inventory.json` and role definitions from `profile_infra.yaml` at runtime.
- **Drift reporting.** The `lab-runner` tools module computes SYNCED/DRIFT status and feeds it into the Raphael system prompt for AI-aware infrastructure monitoring.

### Playbook Flow

1. **Inventory load** — Ansible reads `inventory.json` to resolve all target hosts.
2. **Profile evaluation** — `profile_infra.yaml` defines what roles each node should carry.
3. **Role application** — Playbooks apply configurations to bring detected state in line with defined state.
4. **Drift verification** — Post-run, the 3-state model re-evaluates and reports SYNCED or DRIFT.

### Integration with Raphael Control Plane

The drift detection output is consumed by `build_system_prompt()` in `lab-runner/tools/__init__.py`, which assembles context sections including the Cluster 3-State Architecture summary. This allows the Raphael AI to reason about infrastructure state conversationally — asking "what's drifted?" or "what's the cluster status?" yields grounded, real-time answers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A state mismatch where a node's actual configuration (detected) differs from its intended configuration (defined). |
| **SYNCED** | Status indicating defined and detected states match — no drift present. |
| **3-State Model** | The architecture pattern evaluating each node across defined roles, detected roles, and future roles. |
| **Inventory** | In Ansible, the file (here `inventory.json`) that lists all managed hosts and their connection parameters. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | A server application for running large language models locally for inference tasks. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:20 AM EST.*
