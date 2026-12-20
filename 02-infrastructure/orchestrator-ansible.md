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

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any provisioning action.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Raphael Control Plane Integration

The `raphael-web` service runs on `ai-master` and consumes the cluster state data. The `lab-runner` tools module loads a registry of available provisioning tools and constructs a system prompt that includes the Cluster 3-State summary. This means Raphael can reason about infrastructure state contextually — it knows which nodes are drifted, which roles are assigned, and what services are active — before deciding whether to invoke an Ansible playbook.

The registry is loaded via `reload_registry()`, and the prompt builder accepts an optional `only_tools` filter to restrict which provisioning capabilities are exposed in a given context.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller lives at `~/homelab-iac` on `ai-master`. All playbooks reference nodes by hostname variable rather than hardcoded IP, making the setup portable and resilient to network changes.

### Execution Model

- **No automatic halt** — the system never pauses or blocks on its own. All infrastructure changes require explicit Ansible playbook approval.
- **Manual trigger** — provisioning actions are initiated by the operator or by Raphael through the tool registry, but always gated behind playbook execution.
- **Dynamic resolution** — addresses and specs are pulled at runtime from `inventory.json` and `profile_infra.yaml`, so no manual IP updates are needed when hardware changes.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Drift Monitoring Workflow

1. `profile_infra.yaml` defines expected roles per node.
2. At evaluation time, detected roles are compared against defined roles.
3. Mismatches produce a `DRIFT` flag in the cluster state summary.
4. The summary is injected into Raphael's system prompt via `build_system_prompt`.
5. Operator reviews drift status and approves any corrective Ansible playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **DRIFT** | A status flag indicating a node's actual state differs from its defined/intended state. |
| **SYNCED** | A status flag indicating a node's actual state matches its defined/intended state. |
| **Cluster 3-State Model** | An architecture pattern evaluating each node across defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Registry** | A Python-level catalog of available provisioning tools that Raphael can invoke. |
| **System Prompt** | The initial instruction set given to an AI model, shaping its behavior and context awareness. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:52 AM EST.*
