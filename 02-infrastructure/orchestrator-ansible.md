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

- **`roles.defined`** vs. **`roles.detected`** — the intended role assignment against what is actually observed on the node.
- **`services.defined`** vs. **`services.detected`** — the expected service set against what is running.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is flagged `SYNCED`. This logic is implemented in `lab-runner/tools/__init__.py` and feeds into the system prompt builder, ensuring the Raphael control plane always has an accurate, real-time picture of cluster state.

The drift output format for each node looks like:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This is surfaced under a **Cluster 3-State Architecture** section, giving operators an immediate visual cue of which nodes need attention.

### Dynamic Address Resolution

Addresses are never hardcoded. Instead, playbooks and tools reference variables like `${INVENTORY.ai-master.ip}`, which resolve at runtime from `inventory.json`. This means:

- IP changes (e.g., DHCP renewals, network reconfigurations) require only an update to `inventory.json`.
- No playbook edits are needed when infrastructure shifts.
- The `profile_infra.yaml` file defines the role slot topology independently of addressing.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection, registry, system prompt builder |

### Raphael Control Plane Integration

The `lab-runner` module maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles context for the Raphael AI by:

1. Loading the tool registry via `reload_registry()`.
2. Filtering tools if a specific subset is requested.
3. Appending the Cluster 3-State Architecture section with live drift status.

This ensures the AI assistant always operates with current infrastructure awareness.

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. Execution follows a strict approval model:

- **No automatic halt** — the system never stops itself. All changes to infrastructure state require explicit playbook invocation and approval.
- **Stateless controller** — `ai-master` does not run workloads; it only orchestrates.

### Playbook Workflow

1. **Update `inventory.json`** if node addresses have changed.
2. **Update `profile_infra.yaml`** if role assignments or service mappings need modification.
3. **Run the Ansible playbook** from `ai-master` to apply changes across the cluster.
4. **Verify drift status** — the `lab-runner` tooling will report `SYNCED` or `DRIFT` for each node post-execution.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Network & Storage

The `orin-nano` node serves as the **NFS** provider and **Qdrant** vector database host, making it a critical dependency for RAG operations across the cluster. The `agx-orin` node maintains a **RAG mirror**, providing redundancy for retrieval-augmented generation workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents from a vector database before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to share folders over the network so other machines can read/write them as if local. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., voice commands becoming text input). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, widely used for AI inference and training. |
| **IaC** | Infrastructure as Code — managing servers, networks, and services through code and config files rather than manual setup. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* state (what it actually is). |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no action needed. |
| **Cluster 3-State Model** | The architecture pattern where each node tracks three states: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **Vector Database** | A specialized database (like Qdrant) optimized for storing and searching high-dimensional embeddings, used for semantic similarity search in RAG. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target nodes — the unit of automation. |
| **Registry** | In `lab-runner`, a dictionary mapping tool names to their metadata and descriptions, used to build the AI's system prompt. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:45 PM EST.*
