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

1. **Defined Roles** — what the node *should* be running, as declared in `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection logic compares defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; if both match, it's `SYNCED`. This is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory, extracts their `roles` and `services` dictionaries, and produces a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This status feeds into the Raphael control plane's system prompt builder, giving the AI real-time awareness of infrastructure state before executing any provisioning action.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill definitions and tool registry |

### Raphael Control Plane Integration

The `lab-runner` tools module maintains a **skill registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles context from this registry and the cluster state, producing the system prompt that Raphael uses to understand available tools and current infrastructure health. The `reload_registry()` function ensures the registry stays current without requiring a full restart.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. All playbooks reference nodes by hostname variable rather than hardcoded IPs:

```yaml
hosts: "{{ INVENTORY.orin-nano.ip }}"
```

This pattern ensures that any IP reassignment (e.g., DHCP change, network reconfiguration) only requires updating `inventory.json` — no playbook modifications needed.

### Execution Model

- **No automatic halts**: The system never stops itself. All infrastructure changes require explicit playbook execution.
- **Manual approval gate**: Before any provisioning action runs, the operator must invoke the relevant Ansible playbook. This prevents unintended state changes.
- **Stateless controller**: `ai-master` runs the controller but is not a workload target, keeping the control plane responsive even under heavy cluster load.

### Drift Resolution Workflow

1. `lab-runner` evaluates all nodes against `profile_infra.yaml`.
2. Nodes with `DRIFT` status are reported to the Raphael control plane.
3. The operator reviews drift reports and decides whether to run corrective playbooks.
4. Playbooks execute against affected nodes, reconciling defined vs. detected state.
5. Subsequent evaluations confirm `SYNCED` status.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing machines to share files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **DRIFT** | A status flag indicating that a node's actual running state differs from its declared/intended state. |
| **SYNCED** | A status flag indicating that a node's actual state matches its declared/intended state. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Cluster 3-State Model** | The provisioning pattern where each node is tracked across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration or deployment on target hosts. |
| **Inventory** | The Ansible concept of a structured list of managed hosts and their connection variables. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **llama-server** | A lightweight server for running large language model inference on local hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:40 PM EST.*
