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

### Inventory & Profile Files

The two foundational configuration files work in concert:

| File | Purpose | Key Contents |
|:---|:---|:---|
| `inventory.json` | Host-to-IP mapping | Hostnames, IPs, SSH connection details |
| `profile_infra.yaml` | Role & service definitions | Role slots, service assignments, infra profiles |

`profile_infra.yaml` is the authoritative declaration of what each node *should* be doing. It defines role slots (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist) and maps services like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server` to specific hosts.

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node across three dimensions:

1. **Defined roles** — what `profile_infra.yaml` declares the node should run.
2. **Detected roles** — what is actually observed running on the node.
3. **Future roles** — planned or upcoming role assignments.

When defined and detected roles or services diverge, the node is flagged `DRIFT`. When they match, it is flagged `SYNCED`. This evaluation is performed programmatically in `lab-runner/tools/__init__.py`, which iterates over all nodes, compares `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected`, and outputs a status line per host.

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), ensuring the AI assistant always has an accurate, real-time picture of cluster state before responding to operational queries.

### Service Assignments by Node

| Hostname | Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **no automatic halt** policy — the system never stops itself. Instead, any change to infrastructure state requires explicit playbook approval and execution. This prevents runaway automation from destabilizing the cluster.

### Playbook Workflow

1. **Edit `profile_infra.yaml`** to declare desired role or service changes.
2. **Update `inventory.json`** if host addresses or connection parameters have changed.
3. **Run the relevant Ansible playbook** from `ai-master` to apply changes to target nodes.
4. **Drift detection** runs automatically via `lab-runner` tooling, comparing defined vs detected state and flagging any divergence.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables like `${INVENTORY.orin-nano.ip}` or `${INVENTORY.agx-orin.ip}`. This means:

- IP changes only require a single edit to `inventory.json`.
- All playbooks and role assignments automatically pick up the new address.
- No stale references accumulate across the repository.

### Integration with Raphael Control Plane

The drift detection output is consumed by `lab-runner/tools/__init__.py`, which builds structured sections including the "Cluster 3-State Architecture" summary. This is injected into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant full visibility into which nodes are `SYNCED` or `DRIFT` at query time. The registry is reloaded on each invocation (`reload_registry()`), ensuring fresh state.

### Key Design Principles

- **Stateless controller**: `ai-master` orchestrates but does not run heavy workloads.
- **Single source of truth**: `homelab-iac` is the canonical repo for all infra state.
- **Explicit approval**: No automatic halts or unattended changes.
- **Dynamic resolution**: All addresses resolve from inventory variables, never hardcoded.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's declared (defined) configuration does not match its actual (detected) running state. |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state — no divergence. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | An Ansible concept — a file (here `inventory.json`) listing all managed

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:47 PM EST.*
