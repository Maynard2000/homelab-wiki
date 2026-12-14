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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against their **detected** counterparts. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line reporting its three-state tuple:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), which assembles tool metadata and cluster state into a context window the LLM can reason over. The result is that Raphael always knows the current infrastructure topology without manual intervention.

### Key Files

| File | Location | Purpose |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Hostname-to-IP mapping, connection vars |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots, service defs, infra profiles |
| `ARCHITECTURE.md` | `~/homelab-iac` | Canonical architecture reference |
| `__init__.py` | `lab-runner/tools/` | Drift detection & prompt builder |
| `SKILLS.md` | `lab-runner/` | Skill registry & tool definitions |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks reference variables like `${INVENTORY.ai-master.ip}` which resolve at runtime from `inventory.json`. This means IP changes (DHCP renewals, re-addressing) require updating only the inventory file — no playbook edits needed.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Execution Model

All provisioning runs **manually triggered** from `ai-master`. There is no auto-halt or automatic execution pipeline — changes to `profile_infra.yaml` or `inventory.json` do not propagate until an operator explicitly runs the relevant Ansible playbook. This is a deliberate safety design choice documented in `ARCHITECTURE.md`.

### Playbook Flow

1. **Edit** `profile_infra.yaml` or `inventory.json` to declare desired state.
2. **Run** the appropriate Ansible playbook from `~/homelab-iac` on the control plane.
3. **Drift check** — `lab-runner` tooling compares defined vs. detected state post-run.
4. **Verify** — Raphael's system prompt reflects updated cluster topology on next invocation.

### Ports & Connections

The architecture relies on SSH for Ansible transport (standard Ansible behavior via `inventory.json` connection details). NFS is served from `orin-nano` to other nodes. The `raphael-router` on `orin-nano` handles fast triage routing between nodes.

### Stateless Controller Principle

`ai-master` runs only lightweight services (`raphael-web`, Ansible). Heavy workloads — GPU inference, RAG indexing, STT/TTS — are delegated to `maynard-Z170N-Gaming-5`, `agx-orin`, and `orin-nano` respectively. This keeps the control plane responsive and simplifies recovery: if a worker node fails, the controller remains operational for diagnosis and re-provisioning.

### Future Roles

The 3-state model includes a `future_roles` field per node, allowing planned role assignments that haven't yet been deployed. This supports staged rollouts — you can declare intent in `profile_infra.yaml` before executing the playbook, and drift detection will show the gap until deployment completes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, improving factual accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share folders that other machines can mount and read/write over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text (e.g., Whisper). |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for fast LLM inference. |
| **Drift** | A mismatch between what infrastructure *should* look like (defined state) and what it *actually* looks like (detected state). |
| **SYNCED** | The opposite of drift — defined and detected states match perfectly. |
| **3-State Model** | Tracking each node's roles in three dimensions: what's defined (desired), what's detected (actual), and what's future (planned). |
| **Control Plane** | The node responsible for orchestration and decision-making, as opposed to worker nodes that run workloads. |
| **Stateless** | A design principle where a system doesn't retain session data between operations — making it easier to restart, replace, or scale. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **llama-server** | A lightweight HTTP server that runs LLM models locally for inference (text generation). |
| **Playbook** | An Ansible YAML file containing a list of tasks to execute on target hosts. |
| **DHCP

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:39 PM EST.*
