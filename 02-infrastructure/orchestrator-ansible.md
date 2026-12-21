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

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair mismatches, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a structured status line per node:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation with Qdrant
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but serve different tiers: fast tactical inference versus high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller lives at `~/homelab-iac` on `ai-master`. All playbooks reference inventory variables rather than hardcoded addresses, making the entire setup portable and self-healing when IPs change.

### Execution Model

- **No automatic halts.** The system never stops itself. All infrastructure changes require explicit Ansible playbook approval before execution.
- **Dynamic resolution.** Playbooks pull host addresses from `inventory.json` and role definitions from `profile_infra.yaml` at runtime.
- **Drift reporting.** The `lab-runner` tools generate cluster state reports that are injected into the Raphael system prompt, enabling the AI to reason about infrastructure health.

### Playbook Workflow

1. Update `profile_infra.yaml` with desired role/service changes.
2. Update `inventory.json` if node addresses have changed.
3. Run the relevant Ansible playbook from `ai-master`.
4. Post-run drift detection flags any `DRIFT` nodes for review.

### Integration with Raphael

The `lab-runner/tools/__init__.py` module loads the node registry via `reload_registry()`, iterates over all nodes, and produces the Cluster 3-State architecture summary. This summary is concatenated into the system prompt built by `build_system_prompt()`, which can optionally filter to specific tools via the `only_tools` parameter.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local storage. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration does not match its *detected* (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | A server application that hosts and serves LLM (Large Language Model) inference, typically on GPU hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:07 PM EST.*
