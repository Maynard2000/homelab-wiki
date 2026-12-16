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
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service bindings vs. live service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This check is performed programmatically by iterating over the `nodes` dictionary in the lab-runner registry:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node line in the architecture report includes its three-state tuple:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This gives the Raphael control plane real-time visibility into infrastructure health without manual auditing.

### Raphael Control Plane Integration

The `lab-runner` tools registry (`lab-runner/tools/__init__.py`) loads the node registry at import time via `reload_registry()`. The `build_system_prompt()` function assembles context from the registry, including the Cluster 3-State architecture section, which is injected into the Raphael system prompt. This means Raphael is aware of current infrastructure state and can reason about drift, role assignments, and provisioning decisions conversationally.

### Role Slot Details

| Role Slot | Key Services |
|:---|:---|
| Control Plane (`ai-master`) | `raphael-web`, Ansible |
| Sensory & RAG Hub (`orin-nano`) | `raphael-router`, `raphael-stt`/`tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5`) | `llama-server` (fast code & ops) |
| Tier-2 Deep Strategist (`agx-orin`) | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The Sensory & RAG Hub on `orin-nano` carries the densest service load — it handles fast triage routing, speech-to-text and text-to-speech pipelines, vector database operations via Qdrant, the RAG retrieval service, the OtterWiki knowledge base, and NFS exports for shared storage.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through the `homelab-iac` repository on `ai-master`. The deployment model enforces a **no-automatic-halt** policy: the system never stops or pauses execution autonomously. Every change — whether adding a service, reassigning a role, or updating an IP — requires explicit Ansible playbook approval before it runs.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IP. The pattern used throughout:

```
${INVENTORY.<hostname>.ip}
```

This resolves at runtime from `inventory.json`, meaning:

1. IP changes only require a single edit to `inventory.json`.
2. All playbooks, roles, and service definitions pick up the change automatically.
3. No stale references accumulate across the repository.

### Drift Monitoring Workflow

1. **Define** — Set desired roles/services in `profile_infra.yaml`.
2. **Detect** — Ansible gathers facts from live nodes to determine actual state.
3. **Compare** — The lab-runner registry evaluates defined vs. detected for roles and services.
4. **Flag** — Nodes are marked `DRIFT` or `SYNCED` in the architecture report.
5. **Remediate** — Drifted nodes trigger a playbook run to reconcile state.

### System Prompt Integration

The `build_system_prompt()` function in `lab-runner/tools/__init__.py` supports selective tool inclusion via the `only_tools` parameter. When building context, it pulls in the Cluster 3-State section alongside tool descriptions, giving Raphael a unified view of both its available capabilities and the current infrastructure topology.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share file storage over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **IP** | Internet Protocol address — a unique numerical label assigned to each device on a network. |
| **YAML** | "YAML Ain't Markup Language" — a human-readable data format used for configuration files. |
| **Drift** | A state mismatch between what a node is *defined* to run and what it is *detected* to actually run. |
| **SYNCED** | The opposite of drift — defined and detected states match perfectly. |
| **Cluster 3-State Model** | An architecture pattern tracking three dimensions per node: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and their order, used to automate infrastructure changes. |
| **Registry** | A Python module (`lab-runner/tools/__

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:58 AM EST.*
