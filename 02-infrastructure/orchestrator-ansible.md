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

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This check is performed programmatically:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster health and role alignment.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. It defines which role slots are active, which services bind to which nodes, and what future roles are planned but not yet deployed.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Plan** — Run the relevant playbook in check/dry-run mode.
3. **Approve** — Explicitly approve the playbook execution (no automatic halt or auto-apply).
4. **Execute** — Run the playbook against target nodes using inventory-resolved addresses.
5. **Verify** — Drift detection confirms `SYNCED` state post-deployment.

### Connection & Address Resolution

Nodes are never referenced by hardcoded IP. Instead, playbooks use inventory variables:

| Variable Pattern | Resolves To |
|:---|:---|
| `${INVENTORY.ai-master.ip}` | Current IP of `ai-master` |
| `${INVENTORY.orin-nano.ip}` | Current IP of `orin-nano` |
| `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | Current IP of `maynard-Z170N-Gaming-5` |
| `${INVENTORY.agx-orin.ip}` | Current IP of `agx-orin` |

This means if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all playbooks and role references remain valid.

### Drift Detection Integration

The drift detection logic lives in `lab-runner/tools/__init__.py` and runs as part of the Raphael tool registry. It reads node configurations, compares defined vs. detected roles and services, and outputs status lines that feed into the system prompt. This gives Raphael contextual awareness of cluster state without requiring manual status checks.

### Safety Principle

The system enforces a strict **no automatic halt** policy. Ansible playbooks require explicit approval before execution. This prevents accidental service disruption while still allowing rapid iteration when changes are intentional.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined (declared) state differs from its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined state matches its detected state — no divergence. |
| **NFS** | Network File System — a protocol allowing remote hosts to access files over a network as if locally attached. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **Cluster 3-State Model** | The architecture pattern where each node tracks three states: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible YAML file defining a set of tasks to execute against target hosts. |
| **Inventory** | The Ansible configuration file (`inventory.json`) listing all managed hosts and their connection parameters. |
| **Dry-run** | Executing a playbook in check mode to preview changes without applying them. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:30 AM EST.*
