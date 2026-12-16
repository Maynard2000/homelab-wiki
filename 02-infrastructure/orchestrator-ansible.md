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
- **Services** — declared service assignments vs. detected service state.

The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster topology and any divergence from desired state.

### Raphael Control Plane Integration

The `lab-runner/tools/__init__.py` module maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata. The `reload_registry()` function refreshes this registry at runtime. The `build_system_prompt()` function assembles context from:

1. **Node state** — the Cluster 3-State architecture summary with drift flags.
2. **Tool metadata** — sorted list of available tools with descriptions.

This means the Ansible-defined infrastructure state directly informs the AI's operational awareness. When a playbook changes a node's role, the next registry reload reflects that change.

### Profile Infrastructure Details

`profile_infra.yaml` is the authoritative definition of what each node *should* be doing. It defines:

- **Role slots** — the functional category each node occupies (Control Plane, Sensory & RAG Hub, Tier-1, Tier-2).
- **Service assignments** — which Raphael services (`raphael-web`, `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`) run on which nodes.
- **Infrastructure profiles** — hardware-aware configuration that accounts for GPU availability, memory constraints, and network topology.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning follows a **manual approval gate**:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Review** changes via git diff on the `homelab-iac` repository.
3. **Execute** Ansible playbooks explicitly — no automatic halt or auto-apply.

This design prevents unintended cluster-wide changes from propagating without human review.

### Playbook Flow

```
homelab-iac/
├── inventory.json          # Host → IP resolution
├── profile_infra.yaml      # Role & service definitions
├── ARCHITECTURE.md         # Canonical reference
└── playbooks/              # Role-specific Ansible playbooks
```

Playbooks target nodes by hostname (resolved through inventory variables), not by IP. This means:

- **No hardcoded addresses** in any playbook.
- **IP changes** only require updating `inventory.json`.
- **Role changes** only require updating `profile_infra.yaml`.

### Service Deployment Map

| Hostname | Deployed Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Drift Monitoring

Drift detection runs as part of the `lab-runner` tooling, not as a separate cron job or monitoring stack. When Raphael needs cluster awareness, it calls the node-state builder which reads current configuration and compares it against detected state. This keeps the monitoring lightweight and integrated rather than requiring a separate Prometheus/Grafana stack for homelab-scale infrastructure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **IaC** | Infrastructure as Code — managing infrastructure through code and automation rather than manual setup. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration differs from its *detected* (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no divergence. |
| **Cluster 3-State Model** | The architecture pattern where each node tracks three states: *defined roles* (desired), *detected roles* (actual), and *future roles* (planned). |
| **Registry** | In `lab-runner`, the in-memory dictionary mapping tool names to their metadata, used to build the AI's system prompt. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target hosts. |
| **Inventory** | Ansible's mapping of hostnames to connection details (IPs,

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:43 PM EST.*
