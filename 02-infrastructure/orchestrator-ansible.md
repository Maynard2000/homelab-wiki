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

The provisioning system evaluates each node against three role dimensions:

| State | Meaning |
|:---|:---|
| `defined` | Roles declared in `profile_infra.yaml` |
| `detected` | Roles actually found running on the node |
| `future` | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when `defined` services don't match `detected` services — the node is flagged **`DRIFT`**. When they align, the node is **`SYNCED`**. This check is performed programmatically in the lab-runner tooling, which iterates over all nodes in the inventory and compares their role and service dictionaries:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative definition of what each node *should* be doing. It assigns services like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server` to specific role slots. The `inventory.json` file handles the networking layer — resolving hostnames to IPs so playbooks never hardcode addresses.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. All playbooks reference inventory variables rather than static IPs, making the setup portable and resilient to network changes.

### Execution Model

- **No automatic halt**: The system never stops itself. Any infrastructure change requires explicit playbook execution — there is no auto-remediation or self-healing that runs without human approval.
- **Explicit approval**: Changes are applied only when an operator runs the relevant Ansible playbook. This is a deliberate design choice to prevent unintended cascading changes.
- **Dynamic resolution**: At playbook runtime, `inventory.json` and `profile_infra.yaml` are parsed to resolve all host addresses and role assignments. This means a single playbook run can detect drift across the entire cluster.

### Drift Detection Workflow

1. **Inventory load**: The system reads `inventory.json` to enumerate all managed nodes.
2. **Profile comparison**: For each node, `profile_infra.yaml` defines the expected roles and services.
3. **Live detection**: The system probes each node to detect what roles and services are actually running.
4. **State evaluation**: Defined vs. detected states are compared. Mismatches produce a `DRIFT` flag; matches produce `SYNCED`.
5. **Report generation**: Results are compiled into a status report with per-node drift lines, suitable for inclusion in system prompts or operational dashboards.

### Integration with Raphael Control Plane

The drift detection output feeds into the Raphael system prompt builder (`build_system_prompt` in `lab-runner/tools/__init__.py`). This means the AI control plane is always aware of the current cluster state — including any drift — and can factor that into its reasoning and recommendations. The tool registry (`REGISTRY`) is reloaded on each invocation via `reload_registry()`, ensuring fresh state.

### Best Practices

- **Never hardcode IPs** in playbooks — always use `${INVENTORY.<hostname>.ip}` variables.
- **Update `profile_infra.yaml` first** when adding new roles or services, then run playbooks to reconcile.
- **Check drift status** before and after playbook runs to confirm `SYNCED` state.
- **Treat `ai-master` as stateless** — don't deploy workloads that require persistent local state on the control plane node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration doesn't match what's actually running on it. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected running state. |
| **Cluster 3-State Model** | An architecture pattern where each node is evaluated across three dimensions: defined roles (what it should be), detected roles (what it is), and future roles (what it will become). |
| **Play

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:36 AM EST.*
