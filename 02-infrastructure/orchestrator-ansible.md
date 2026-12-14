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

The `lab-runner` tooling reads the cluster node registry and compares each node's **defined** roles and services against their **detected** counterparts. The logic is straightforward:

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

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any provisioning action.

### Key Files & Their Roles

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection vars |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference (DIR-006, DIR-008) |
| `lab-runner/tools/__init__.py` | Drift detection, registry reload, prompt builder |

### Dynamic Address Resolution

Address variables follow the pattern `${INVENTORY.<hostname>.ip}`, ensuring that playbooks never embed raw IPs. When a node's address changes, only `inventory.json` needs updating — all playbooks and role references resolve automatically.

## Deployment & Wiring

### Execution Model

All provisioning actions flow through explicit Ansible playbook invocations from `ai-master`. The design enforces a **no-automatic-halt** policy: the system will never pause or stop itself without human approval. This means:

1. **Drift is detected and reported** — but never auto-remediated.
2. **Playbook changes require manual review** before execution.
3. **The `lab-runner` registry reloads** on invocation (`reload_registry()`), ensuring fresh state each run.

### Playbook Flow

```
ai-master (Ansible Controller)
  ├── inventory.json  → resolves host IPs
  ├── profile_infra.yaml → assigns roles/services
  └── ansible-playbook → targets cluster nodes
        ├── orin-nano (Sensory & RAG Hub)
        ├── maynard-Z170N-Gaming-5 (Tier-1 GPU)
        └── agx-orin (Tier-2 Deep)
```

### Registry & Prompt Integration

The `lab-runner` tools module exposes:

- **`reload_registry()`** — refreshes the in-memory tool/node registry.
- **`build_system_prompt(only_tools)`** — constructs the AI system prompt, optionally filtered to specific tools. This is how Raphael receives cluster state context before acting.

The registry is sorted alphabetically by tool name, and each entry carries a `desc` metadata field for human-readable documentation within prompts.

### Operational Notes

- The `profile_infra.yaml` file is the authoritative source for which services run on which nodes (referenced as `DIR-006` in architecture docs).
- Node directory references (e.g., `DIR-008`) map to physical or logical locations in the infrastructure documentation.
- All four nodes are treated as Ansible targets except `ai-master`, which acts purely as the controller.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). |
| **SYNCED** | A status flag indicating that defined and detected states match — no action needed. |
| **Cluster 3-State Model** | The pattern of tracking each node across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing machines to share files over the network as if they were local disks. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to written text and vice versa. |
| **GPU Inference** | Running a trained AI model on a GPU to produce outputs (e.g., text generation) in real time. |
| **Registry** | An in-memory dictionary of available tools and nodes that the `lab-runner` uses to build context for AI prompts. |
| **`reload_registry()`** | A function that refreshes the tool/node registry from disk, ensuring the latest state is used. |
| **`build_system_prompt()`** | A function that assembles the AI's system instructions, including cluster state and available tools. |
| **DIR-006 / DIR-008** | Internal document reference identifiers used in `ARCHITECTURE.md` to cite specific sections or directories. |
| **Stateless Controller** | A design choice where the Ansible control node (`ai-master`) does not run workloads itself — it only orchestrates other nodes. |
| **`llama-server`** | The inference server binary used on GPU nodes to serve large language models for text generation. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:17 PM EST.*
