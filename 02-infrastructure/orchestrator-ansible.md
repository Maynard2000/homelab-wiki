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

1. **Defined Roles** — what `profile_infra.yaml` declares the node *should* run.
2. **Detected Roles** — what the node is *actually* running at scan time.
3. **Future Roles** — planned or staged roles not yet activated.

The `lab-runner` tooling compares defined vs. detected roles and services programmatically. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When they match, it's `SYNCED`. This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This drift detection feeds directly into the Raphael control plane's system prompt via `build_system_prompt()`, giving the AI real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub — handling speech-to-text, text-to-speech, vector database operations (Qdrant), and network file sharing (NFS) simultaneously.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is **no automatic halt** — the system never self-modifies. Every change requires a human to invoke the appropriate playbook, review the planned changes, and approve execution.

### Playbook Repository Structure

The `~/homelab-iac` repository on `ai-master` contains:

- **Playbooks** — top-level orchestration scripts targeting specific node groups or roles.
- **Roles** — reusable Ansible role directories for common tasks (service installation, config management).
- **Inventory & Variables** — `inventory.json` and `profile_infra.yaml` as the dynamic resolution layer.

### Drift Detection Integration

The `lab-runner/tools/__init__.py` module loads the node registry and generates cluster status reports. The `reload_registry()` function refreshes node state, and `build_system_prompt()` assembles the current infrastructure picture into a structured prompt. This means drift detection is not a separate cron job — it's woven into the Raphael AI's operational awareness loop.

### Address Resolution Flow

```
profile_infra.yaml → defines role slots
        ↓
inventory.json → resolves hostname to IP
        ↓
Ansible playbook → targets ${INVENTORY.<hostname>.ip}
        ↓
Node receives config → roles applied
        ↓
Next scan → defined vs. detected compared
        ↓
DRIFT or SYNCED → reported to Raphael
```

### Operational Notes

- The `orin-nano` node's `raphael-router` service acts as the fast triage layer, routing requests before they reach the heavier inference nodes.
- GPU inference on `maynard-Z170N-Gaming-5` is bare-metal (no containerization overhead), optimized for speed on code and ops tasks.
- The `agx-orin` node mirrors Qdrant/RAG data, providing redundancy and offloading vision/ML workloads.
- All address variables use the `${INVENTORY.<hostname>.ip}` pattern, making IP migrations a single-file edit in `inventory.json`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. No agent needed on target nodes — it uses SSH. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure (servers, networks, services) through code and automation rather than manual configuration. |
| **DRIFT** | A status flag meaning a node's *actual* running state doesn't match its *declared* desired state. Signals that something has changed outside the provisioning system. |
| **SYNCED** | A status flag meaning a node's actual state matches its declared desired state. Everything is as expected. |
| **Cluster 3-State Model** | The evaluation framework where each node is assessed across three dimensions: what it's *defined* to do, what it's *detected* doing, and what it's *planned* to do in the future. |
| **NFS** | Network File System — a protocol allowing a machine to access files over the network as if they were local. Used here for shared storage from `orin-nano`. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **Qdrant** | A vector database used to store and search embeddings (numerical representations of text/images) for the RAG pipeline. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference workloads. |
| **Bare-metal** | Running software directly on hardware without a hypervisor or container layer, maximizing performance. |
| **Playbook** | An Ansible script (written in YAML) that defines a

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:39 AM EST.*
