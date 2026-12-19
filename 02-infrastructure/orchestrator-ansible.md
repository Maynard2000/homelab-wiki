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

### Drift Detection Logic

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** versus **detected** state across two dimensions: **roles** and **services**. The logic is straightforward:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster topology and any configuration mismatches.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill/tool definitions |

### Role Slot Details

- **Control Plane (`ai-master`)**: Runs `raphael-web` (the Raphael control plane UI/API) and serves as the Ansible execution host. Stateless by design — no heavy compute workloads.
- **Sensory & RAG Hub (`orin-nano`)**: The most service-dense node. Hosts the fast triage router (`raphael-router`), speech-to-text and text-to-speech (`raphael-stt`/`raphael-tts`), the Qdrant vector database with `raphael-rag`, OtterWiki, and NFS shares.
- **Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5`)**: Dedicated bare-metal GPU node running `llama-server` for fast code generation and operational tasks. Optimized for low-latency inference.
- **Tier-2 Deep Strategist (`agx-orin`)**: High-context deep reasoning node, also running `llama-server`. Maintains a Qdrant/RAG mirror and handles vision/ML offload workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning flows through `ai-master` as the Ansible controller. The workflow is:

1. **Inventory Resolution** — `inventory.json` provides the target host list with IP addresses and SSH connection parameters.
2. **Role Assignment** — `profile_infra.yaml` maps each host to its defined role slot and service stack.
3. **Playbook Execution** — Ansible playbooks in `~/homelab-iac` are run manually or on-demand. There is no automatic halt or auto-remediation; every change requires explicit approval.

### Drift Monitoring

The `lab-runner` tools continuously evaluate cluster state. When drift is detected (defined ≠ detected), the status is surfaced in Raphael's system prompt context, alerting the operator that manual intervention via Ansible is needed. This is a **read-only observation** — the system never auto-corrects.

### Address Variable Convention

All host references in playbooks and documentation use the variable pattern:

```
${INVENTORY.<hostname>.ip}
```

This ensures that if a node's IP changes, only `inventory.json` needs updating — no playbook rewrites required.

### Service Deployment by Node

| Hostname | Key Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Operational Principles

- **No automatic halt** — the system is designed to never stop itself. Drift is reported, not auto-fixed.
- **Explicit approval** — all infrastructure changes flow through manual Ansible playbook execution.
- **Stateless controller** — `ai-master` orchestrates but does not accumulate workload state.
- **Dynamic resolution** — zero hardcoded IPs; everything resolves from inventory variables.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing remote hosts to access files over a network as if locally mounted. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings for semantic search and RAG. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match. |
| **3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* (planned) roles. |
| **Playbook** | An Ansible file containing a list of tasks or roles to execute on target hosts. |
| **Inventory** | The Ansible configuration file (`inventory.json`) listing all managed hosts and their connection details. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running user workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:03 AM EST.*
