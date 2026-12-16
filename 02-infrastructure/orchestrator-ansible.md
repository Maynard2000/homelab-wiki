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

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running at evaluation time.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic (visible in `lab-runner/tools/__init__.py`) iterates over all nodes, checks whether `roles.defined` matches `roles.detected` and `services.defined` matches `services.detected`, and assigns a status:

- **`SYNCED`** — defined and detected states match; no action needed.
- **`DRIFT`** — divergence detected; manual review and playbook execution required.

This drift detection feeds into the Raphael control plane's system prompt builder, which constructs context about the current cluster state for AI-assisted operations.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub for voice interfaces (STT/TTS), vector storage (Qdrant), retrieval-augmented generation (`raphael-rag`), wiki serving (OtterWiki), and network-attached storage (NFS).

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the cluster will never freeze or stop due to a provisioning error. Instead, failures are surfaced for manual intervention.

**Key operational principles:**

- **Single control point**: All playbooks execute from `~/homelab-iac` on `ai-master`.
- **Dynamic inventory**: IP addresses and host references resolve at runtime from `inventory.json`, eliminating stale hardcoded values.
- **Profile-driven roles**: `profile_infra.yaml` is the authoritative source for what each node should run. Changing a node's role requires editing this file and re-running the relevant playbook.
- **Approval-gated changes**: No playbook executes without explicit approval, preventing accidental infrastructure disruption.

### Drift Monitoring Integration

The drift detection system integrates with the `lab-runner` tool registry. When Raphael's system prompt is built, it includes a **Cluster 3-State Architecture** section listing each node's current drift status, defined roles, detected roles, and future roles. This gives the AI assistant real-time visibility into infrastructure health during conversations.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` contains:

- Playbooks for provisioning and configuring each node role.
- The `inventory.json` file for host resolution.
- The `profile_infra.yaml` for role and service definitions.
- The `ARCHITECTURE.md` as the canonical reference document.

To provision or reconfigure a node, the workflow is:

1. Update `profile_infra.yaml` with desired role/service changes.
2. Review the diff and approve the changes.
3. Execute the relevant Ansible playbook from `ai-master`.
4. Verify drift status returns to `SYNCED` for the affected node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local storage. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status indicating that a node's defined configuration (what it should be) diverges from its detected state (what it actually is). |
| **SYNCED** | A status indicating that a node's defined and detected states match — no action required. |
| **Cluster 3-State Model** | The provisioning pattern of tracking each node across three dimensions: defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration (`inventory.json`) that maps hostnames to IP addresses and connection parameters. |
| **Profile** | The infrastructure profile (`profile_infra.yaml`) defining role slots, service assignments, and node capabilities. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **LLM** | Large Language Model — the AI models (e.g., `llama-server`) that

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:03 PM EST.*
