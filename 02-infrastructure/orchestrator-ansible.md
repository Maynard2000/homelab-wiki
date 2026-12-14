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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against its **detected** roles and services. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state. The drift check covers both **roles** and **services** independently — a mismatch in either dimension flags the node as `DRIFT`.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |

### Address Resolution

All node addresses use variable interpolation rather than hardcoded values. For example, `ai-master` resolves via `${INVENTORY.ai-master.ip}`. This pattern applies across all four nodes, ensuring that IP changes only require an update to `inventory.json` — playbooks and profiles remain untouched.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs exclusively on `ai-master`. All playbook executions target remote nodes via SSH, using connection details resolved from `inventory.json`. The workflow follows a strict approval gate:

1. **Define** desired state in `profile_infra.yaml`.
2. **Detect** current state via Ansible fact-gathering or `lab-runner` tooling.
3. **Compare** defined vs. detected — produce `DRIFT` or `SYNCED` status.
4. **Apply** changes only after explicit playbook approval.

No automatic halt mechanism exists. The system will never stop itself; all state changes are gated behind human-approved Ansible runs.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node's services.
- **Inventory** — `inventory.json` for dynamic host resolution.
- **Profiles** — `profile_infra.yaml` for role and service definitions.
- **Architecture docs** — `ARCHITECTURE.md` as the canonical reference.

### Integration with Raphael

The `lab-runner` tooling bridges Ansible state into the Raphael AI system. The `build_system_prompt` function ingests drift detection output and injects it into the AI's context, allowing Raphael to reason about cluster health and role assignments in real time. The tool registry (`REGISTRY`) is sorted and filtered via `only_tools` parameter, enabling selective tool exposure per conversation context.

### Operational Notes

- The control plane (`ai-master`) is deliberately lightweight — no heavy GPU workloads run here.
- GPU inference is split across two tiers: `maynard-Z170N-Gaming-5` handles fast tactical tasks, while `agx-orin` handles deep strategic reasoning.
- `orin-nano` serves as the sensory hub, handling voice (STT/TTS), routing, vector storage (Qdrant), and network file sharing (NFS).
- All provisioning changes flow through the `homelab-iac` repo — ad-hoc manual changes on nodes will create `DRIFT` until reconciled.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH, using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | Status flag indicating a node's defined roles/services don't match what's actually detected running on it. |
| **SYNCED** | Status flag indicating a node's defined and detected states are in agreement. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where the model retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a node to share directories over the network for remote mounting. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* (planned) roles. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that maps hostnames to connection details. |
| **Profile** | A YAML file (`profile_infra.yaml`) defining role slots, service assignments, and infrastructure profiles for each node. |
| **System Prompt** | The initial instruction set given to an AI model at the start of a conversation, defining its behavior and context. |
| **llama-server** | The inference server running LLM

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:53 AM EST.*
