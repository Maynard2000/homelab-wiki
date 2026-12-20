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

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is *supposed* to run vs. what it *actually* runs.
- **Services** — the same defined-vs-detected check at the service level.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it reports `SYNCED`. This check runs programmatically:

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

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster health.

### Key Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Raphael Control Plane Services

The `ai-master` node runs `raphael-web` as the primary control plane service. The `orin-nano` node carries a dense service stack: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` (retrieval-augmented generation), Qdrant (vector database), OtterWiki, and NFS exports. Both GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) run `llama-server` for inference, differentiated by tier — fast tactical tasks vs. deep strategic reasoning.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. If a configuration change is needed, it requires explicit playbook approval and execution by the operator.

### Dynamic Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These resolve at runtime from `inventory.json`, meaning a node re-addressed on the network requires only an inventory update — no playbook changes.

### Drift Detection Integration

The drift detection logic in `lab-runner/tools/__init__.py` reads node configurations, compares defined vs. detected roles and services, and outputs status lines that feed into the Raphael system prompt. This creates a feedback loop: Ansible provisions → state is detected → drift is reported → Raphael can reason about cluster health.

### Deployment Flow

1. **Define** desired state in `profile_infra.yaml` (roles, services, profiles).
2. **Map** hostnames to IPs in `inventory.json`.
3. **Execute** Ansible playbooks from `ai-master` to converge nodes toward defined state.
4. **Detect** actual state on each node (roles, services running).
5. **Compare** defined vs. detected — flag `DRIFT` or `SYNCED`.
6. **Report** status via `build_system_prompt()` into Raphael's context.

No step triggers an automatic halt. Every convergence action is operator-initiated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. No agent needed on target nodes — it connects over SSH. |
| **RAG** | Retrieval-Augmented Generation. A technique where an AI model fetches relevant documents from a knowledge base before answering, improving accuracy and grounding. |
| **NFS** | Network File System. A protocol allowing one machine to share folders that other machines can mount and use as if they were local. |
| **STT / TTS** | Speech-to-Text (converting spoken audio to written text) and Text-to-Speech (converting written text to spoken audio). |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings — the numerical representations used in RAG systems. |
| **Drift** | A mismatch between what a node is *configured* to do (defined state) and what it is *actually* doing (detected state). Indicates misconfiguration or manual tampering. |
| **SYNCED** | The opposite of drift — defined and detected states match perfectly. |
| **Cluster 3-State Model** | A framework tracking three dimensions per node: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **IaC** | Infrastructure as Code. Managing servers and networks through code (playbooks, config files) rather than manual CLI commands. |
| **GPU Inference** | Running a machine learning model (like an LLM) on a GPU for fast predictions or text generation. |
| **`llama-server`** | The inference server binary used on both GPU nodes to serve large language models for the homelab. |
| **Playbook** | An Ansible YAML file containing a list of tasks to execute on target nodes — the unit of automation. |
| **Inventory** | The Ansible configuration file (`inventory.json`) listing all managed hosts, their addresses, and connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:37 AM EST.*
