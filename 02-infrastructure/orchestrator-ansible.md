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

The `lab-runner` tooling reads node configuration from the inventory and evaluates each node's role and service state. For every host, it compares:

- **`roles.defined`** vs. **`roles.detected`** — the intended role assignment against what is actually running.
- **`services.defined`** vs. **`services.detected`** — the expected service set against what is active.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is `SYNCED`. The output is a structured report listing each node with its three-state profile:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
- hostname [DRIFT]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This report feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state.

### Key Files

| File | Location | Purpose |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Hostname-to-IP mapping, connection vars |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | `~/homelab-iac` | Canonical architecture documentation |
| `__init__.py` | `lab-runner/tools/` | Drift detection & registry loader |
| `SKILLS.md` | `lab-runner/` | Skill definitions referencing infra profiles |

### Dynamic Address Resolution

Address variables follow the pattern `${INVENTORY.<hostname>.ip}`, resolved at runtime from `inventory.json`. This eliminates stale IP references — if a node's address changes, updating `inventory.json` propagates everywhere automatically.

### Raphael Integration

The `lab-runner` tools module exposes a `REGISTRY` of available tools. The `build_system_prompt()` function assembles context including the Cluster 3-State architecture report, ensuring Raphael always operates with current infrastructure awareness. The registry is reloaded on import via `reload_registry()`.

## Deployment & Wiring

### Execution Model

All provisioning changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces:

1. **Explicit approval** — no playbook runs without manual invocation or approval.
2. **No automatic halt** — the system never self-terminates or blocks; it surfaces drift and waits for operator action.
3. **Stateless controller** — `ai-master` runs the playbooks but is not a deployment target for workloads.

### Playbook Flow

```
ai-master (Ansible Controller)
  ├── Reads inventory.json → resolves host IPs
  ├── Reads profile_infra.yaml → assigns roles/services
  ├── Executes playbooks against target nodes
  │     ├── orin-nano → router, STT/TTS, Qdrant, NFS
  │     ├── maynard-Z170N-Gaming-5 → llama-server (fast)
  │     └── agx-orin → llama-server (deep), RAG mirror
  └── Reports drift status via lab-runner tools
```

### Drift Monitoring

Drift detection runs as part of the `lab-runner` tool suite. It reads the current inventory state, compares defined vs. detected roles/services per node, and outputs the 3-state report. This report is consumed by Raphael's system prompt builder to maintain situational awareness.

### Safety Constraints

- **No automatic halt** is ever triggered by the provisioning system.
- All changes require **explicit Ansible playbook approval** — never an automatic halt.
- The control plane remains stateless, ensuring the Ansible controller itself is never a single point of workload failure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems via declarative playbooks written in YAML. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's defined (intended) configuration does not match its detected (actual) configuration. |
| **SYNCED** | A state flag indicating that a node's defined and detected configurations match — no action needed. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Raphael** | The AI assistant/control plane running on `ai-master`, providing orchestration awareness and tool access. |
| **RAG** | Retrieval-Augmented Generation — a technique combining document retrieval with LLM generation for grounded responses. |
| **NFS** | Network File System — a protocol allowing remote file access over a network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services for voice input and output processing. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **llama-server** | The inference server running LLM models on GPU hardware for text generation. |
| **REGISTRY** | The internal dictionary of available tools in `lab-runner`, loaded at import time. |
| **`reload_registry()`** | A function that refreshes the tool registry, called automatically on module import. |
| **`build_system_prompt()`** | A function that assembles Raphael's context window, including infrastructure state reports. |
| **Stateless Controller** | A design principle where the Ansible control node holds no persistent workload state, making it easy to replace or rebuild. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:56 PM EST.*
