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

The `lab-runner` tooling reads node configuration and compares **defined roles/services** against **detected roles/services**. The logic is straightforward:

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

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Role Slot Details

- **`ai-master`** — Stateless control plane. Runs `raphael-web` and serves as the Ansible controller. No heavy workloads.
- **`orin-nano`** — Sensory hub. Hosts `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (voice), Qdrant vector DB with `raphael-rag`, OtterWiki, and NFS shares.
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician. Runs `llama-server` for bare-metal GPU inference on fast code and ops tasks.
- **`agx-orin`** — Tier-2 deep strategist. Runs `llama-server` for high-context deep reasoning, plus a Qdrant/RAG mirror and vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning flows through `~/homelab-iac` on `ai-master`. The workflow is:

1. **Inventory resolution** — `inventory.json` provides host-to-IP mappings; `profile_infra.yaml` assigns roles.
2. **Playbook execution** — Ansible playbooks target nodes by hostname, resolving addresses dynamically via `${INVENTORY.<hostname>.ip}` variables.
3. **Drift check** — After execution, the 3-state model compares defined vs. detected roles. Any mismatch flags `DRIFT` for manual review.
4. **No automatic halt** — The system never auto-halts. All changes require explicit playbook approval.

### System Prompt Integration

The `lab-runner` tooling integrates cluster state into Raphael's system prompt:

- `reload_registry()` loads available tools and skills.
- `build_system_prompt()` assembles the prompt, including the Cluster 3-State Architecture section with per-node drift status.
- Skills are referenced from `profile_infra.yaml` (e.g., `skill0`).

### Wiring Summary

| Component | Host | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` | Orchestrates all provisioning |
| `raphael-web` | `ai-master` | Raphael control plane UI |
| `raphael-router` | `orin-nano` | Fast triage routing |
| `llama-server` | `maynard` / `agx-orin` | GPU inference (Tier-1 / Tier-2) |
| Qdrant + RAG | `orin-nano` | Vector DB, primary RAG |
| NFS | `orin-nano` | Network file sharing |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via playbooks (YAML-based). |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* state (what it actually is). Signals a mismatch needing attention. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — the node is in its expected configuration. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). Drift is flagged when defined ≠ detected. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts — the unit of automation. |
| **Inventory** | Ansible's mapping of hostnames to connection details (IPs, SSH keys), enabling playbooks to target specific machines. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **`llama-server`** | A service that runs large language models locally on GPU hardware for inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:51 PM EST.*
