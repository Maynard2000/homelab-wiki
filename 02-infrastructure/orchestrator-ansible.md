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

The provisioning system evaluates every node against three role dimensions:

| State | Meaning |
|:---|:---|
| **Defined** | Roles declared in `profile_infra.yaml` |
| **Detected** | Roles actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when `defined` services don't match `detected` services — the node is flagged **`DRIFT`**. If everything matches, the node is **`SYNCED`**. This check is performed programmatically by the lab-runner tooling, which iterates over all nodes in the inventory, compares their role and service dictionaries, and outputs a status line per host.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative declaration of what each node *should* be doing. It defines role slots (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist) and maps services like `raphael-web`, `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, `llama-server`, Qdrant, and NFS to specific nodes.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change to infrastructure state requires explicit playbook approval and execution by the operator. This prevents runaway automation from destabilizing the cluster.

### Drift Detection Workflow

1. **Inventory load** — `inventory.json` is parsed to enumerate all managed nodes.
2. **Profile comparison** — Each node's `roles` and `services` dictionaries are compared between `defined` (from `profile_infra.yaml`) and `detected` (from live node state).
3. **Status output** — Each node receives a `DRIFT` or `SYNCED` flag, along with its defined, detected, and future role lists.
4. **Remediation** — If drift is detected, the operator reviews and runs the appropriate Ansible playbook to reconcile.

### System Prompt Integration

The lab-runner's `build_system_prompt()` function integrates cluster state into Raphael's operational context. It loads the tool registry, sorts available tools, and appends the Cluster 3-State architecture summary — giving Raphael real-time awareness of which nodes are synced and which have drifted. This closes the loop between provisioning state and AI-assisted operations.

### Address Resolution

No IP addresses are hardcoded in playbooks. All references use inventory variable syntax:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

This means if a node's IP changes (e.g., DHCP lease renewal), updating `inventory.json` is sufficient — all playbooks and role assignments automatically resolve to the new address.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's declared (defined) roles or services don't match what's actually running (detected). Signals configuration divergence. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no action needed. |
| **NFS** | Network File System — a protocol for sharing files over a network, allowing nodes to mount remote directories. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference workloads. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings, central to the RAG pipeline. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (what it should be), detected roles (what it is), and future roles (what it will become). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration (here, `inventory.json`) that lists all managed hosts and their connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:07 AM EST.*
