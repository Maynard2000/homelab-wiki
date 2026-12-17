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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.orin-nano.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service assignments vs. detected service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This check runs as part of the system prompt builder, producing a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

The `future_roles` field allows forward-planning — a node can be assigned roles it hasn't yet activated, without triggering a false drift alert.

### Raphael Control Plane Services

The control plane on `ai-master` runs `raphael-web`, which builds its system prompt by loading the tool registry (`lab-runner/tools/__init__.py`). This registry is reloaded dynamically via `reload_registry()`, and the prompt is assembled by `build_system_prompt()`, which can filter to specific tools via the `only_tools` parameter. The Cluster 3-State architecture summary is injected directly into the prompt context, giving Raphael real-time awareness of infrastructure drift.

### Sensory & RAG Hub Services

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing for incoming requests.
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech pipelines.
- **Qdrant + `raphael-rag`** — vector database and retrieval-augmented generation.
- **OtterWiki** — wiki service.
- **NFS** — network file sharing for cluster-wide storage.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning flows through `~/homelab-iac` on `ai-master`. The workflow is:

1. **Define** — Update `inventory.json` and `profile_infra.yaml` to reflect desired state.
2. **Plan** — Run the relevant Ansible playbook; review the planned changes.
3. **Approve** — Explicitly approve the playbook execution. No automatic halts or auto-remediation occur.
4. **Execute** — Ansible applies changes to target nodes via SSH using connection details from `inventory.json`.

### Address Resolution

No IP is ever hardcoded in a playbook. All references use inventory variable syntax:

```yaml
${INVENTORY.agx-orin.ip}
```

This means if a node's IP changes (e.g., DHCP renewal), updating `inventory.json` alone propagates the change across all playbooks and role assignments.

### Drift Monitoring Integration

The `lab-runner` tools integrate drift detection into the Raphael control plane. When Raphael builds its system prompt, it reads the current node registry and appends the Cluster 3-State summary. This gives the AI assistant live visibility into whether the cluster matches its declared configuration — enabling it to flag discrepancies during conversation without requiring a separate monitoring stack.

### Playbook Repository Structure

The `homelab-iac` repository is the single source of truth. It contains:

- Playbooks for each role slot (control plane, sensory hub, inference tiers).
- Role definitions that map to `profile_infra.yaml` entries.
- No runtime state — the controller is stateless by design.

Changes to infrastructure are always mediated through version-controlled playbook edits, ensuring an auditable history of all provisioning actions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning and managing infrastructure using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector store before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network as if they were local. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's declared (defined) configuration does not match its actual (detected) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **3-State Model** | The architecture pattern where each node tracks three role dimensions: *defined* (intended), *detected* (actual), and *future* (planned). |
| **Control Plane** | The node responsible for orchestration, decision-making, and coordination — here, `ai-master`. |
| **GPU Inference** | Running machine learning model predictions on a GPU for accelerated performance. |
| **Vector Database** | A specialized database (here, Qdrant) optimized for storing and searching high-dimensional embeddings used in RAG. |
| **Stateless Controller** | A design principle where the orchestration node holds no persistent workload state, making it easy to rebuild or replace. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that maps hostnames to connection details like IP addresses. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:11 AM EST.*
