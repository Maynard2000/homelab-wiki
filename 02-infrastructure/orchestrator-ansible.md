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

### Core Repository: `homelab-iac`

The `~/homelab-iac` directory on `ai-master` contains the full Ansible project. Its key structural elements:

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection variables |
| `profile_infra.yaml` | Role slots, service definitions, infra profiles |
| Playbooks | Targeted role application per node |

### Cluster 3-State Drift Detection

The `lab-runner` tooling (`tools/__init__.py`) implements the drift detection logic. For each node in the inventory, it compares:

- **Defined roles** — what the configuration declares the node should be running.
- **Detected roles** — what is actually observed on the node at runtime.
- **Future roles** — planned or upcoming role assignments not yet active.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it reports `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `profile_infra.yaml` file is the authoritative source for these mappings. Role slot names (e.g., `Control Plane`, `Sensory & RAG Hub`) are defined there and referenced by playbooks to determine which services to install and configure on each target.

---

## Deployment & Wiring

### Execution Model

Ansible runs exclusively from `ai-master`. The workflow is:

1. **Inventory resolution** — `inventory.json` provides hostnames, IPs, and SSH connection details.
2. **Profile loading** — `profile_infra.yaml` assigns roles and services to each node.
3. **Playbook execution** — targeted playbooks apply configuration to specific nodes based on their role slot.
4. **Drift check** — post-execution, the 3-state model validates that detected state matches defined state.

### Key Design Rules

- **No automatic halt.** The system never stops itself. If drift is detected, it is reported — but remediation requires explicit playbook approval.
- **No hardcoded addresses.** All IPs resolve through `${INVENTORY.<hostname>.ip}` variables, making the infrastructure portable across network changes.
- **Stateless controller.** `ai-master` orchestrates but does not run heavy workloads. This keeps the control plane lightweight and reliable.

### Integration with Raphael

The `lab-runner` tools integrate Ansible state into Raphael's awareness:

- `reload_registry()` loads the current tool and node registry.
- `build_system_prompt()` assembles context including the Cluster 3-State architecture summary.
- Node status lines (with `DRIFT`/`SYNCED` flags) are injected into the system prompt so Raphael can reason about infrastructure health.

### Operational Notes

- The `orin-nano` node carries the most service load (router, STT/TTS, RAG, NFS), making it the most critical node for availability.
- Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` but serve different inference tiers — fast tactical vs. deep strategic.
- NFS on `orin-nano` provides shared storage across the cluster, so its availability directly impacts all other nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing nodes to share storage over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **DRIFT** | Status flag indicating that a node's actual state differs from its defined/intended state. |
| **SYNCED** | Status flag indicating that a node's actual state matches its defined/intended state. |
| **Cluster 3-State Model** | Architecture pattern tracking each node's defined roles, detected roles, and future roles to identify configuration drift. |
| **Control Plane** | The orchestration layer that manages and coordinates other nodes without running heavy workloads itself. |
| **Playbook** | An Ansible file containing ordered tasks to configure or deploy to target nodes. |
| **Inventory** | Ansible's mapping of hostnames to connection details (IPs, credentials, groups). |
| **System Prompt** | The initial context given to an AI model at the start of a conversation, defining its knowledge and capabilities. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:12 PM EST.*
