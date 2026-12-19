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
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service assignments vs. detected service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. The drift check iterates all nodes in the inventory:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a per-node status line such as:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

The drift report is injected into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state. This means Raphael can reason about infrastructure health without direct SSH access — the `lab-runner` tools handle data collection and formatting.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml` and consumed by both Ansible playbooks and the drift-detection tooling. Each slot maps to exactly one active hostname at a time. The four slots are:

1. **Control Plane** — lightweight orchestration, Raphael web UI, Ansible execution.
2. **Sensory & RAG Hub** — fast triage routing, speech-to-text/text-to-speech, vector database (Qdrant), NFS shares, and the OtterWiki knowledge base.
3. **Tier-1 Fast Tactician** — bare-metal GPU inference via `llama-server` for latency-sensitive code and ops tasks.
4. **Tier-2 Deep Strategist** — high-context deep reasoning, Qdrant/RAG mirror, and vision/ML offload workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — update `profile_infra.yaml` with desired role/service state.
2. **Plan** — run `ansible-playbook` in check/dry-run mode to preview changes.
3. **Approve** — explicit human approval required before execution.
4. **Apply** — run the playbook to converge nodes toward defined state.
5. **Verify** — drift detection confirms `SYNCED` status post-application.

No automatic halt mechanism exists. If a playbook fails mid-execution, the system does not freeze — it requires manual intervention and re-run. This is a deliberate design choice to avoid cascading failures in a small cluster where manual recovery is faster than automated rollback.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP:

```yaml
host: "${INVENTORY.orin-nano.ip}"
```

This pattern ensures that if a node's IP changes (e.g., DHCP lease renewal), only `inventory.json` needs updating — no playbook edits required. The `inventory.json` file acts as the single address-of-record.

### Integration with Raphael

The `lab-runner` Python package bridges Ansible-managed infrastructure state into Raphael's reasoning loop:

- `reload_registry()` loads available tools and their metadata.
- `build_system_prompt()` assembles context including the Cluster 3-State drift report.
- Raphael receives structured node status and can reason about infrastructure without direct access.

This creates a clean separation: Ansible handles **convergence** (making reality match intent), while Raphael handles **reasoning** (understanding and explaining state).

### Key Design Principles

- **Stateless controller** — `ai-master` orchestrates but doesn't run heavy workloads.
- **No hardcoded IPs** — all addresses resolve from `inventory.json`.
- **Explicit approval** — no automatic execution or halting.
- **Drift visibility** — every node's state is continuously evaluated and surfaced to the AI layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages infrastructure by executing declarative playbooks over SSH. No agent required on target nodes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). Signals that convergence is needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — the node is in its desired configuration. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: *defined roles* (intent), *detected roles* (reality), and *future roles* (planned changes). |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local filesystems. Used here for shared storage on `orin-nano`. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — services that convert audio to text and text to audio, respectively. Hosted on `orin-nano`. |
| **GPU Inference** | Running a machine learning model (like an LLM) on a GPU for fast computation. Here, `llama-server` provides this on Tier-1 and Tier-2 nodes. |
| **Playbook** | An Ansible file (YAML) that defines a sequence of tasks to automate on

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:20 PM EST.*
