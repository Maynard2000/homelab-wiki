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

### Inventory & Profile Files

The two-file pattern is the backbone of dynamic configuration. `inventory.json` provides the Ansible inventory — a JSON structure mapping each hostname to its IP address, SSH connection details, and group membership. `profile_infra.yaml` declares the **desired state** for each node: which roles are assigned, which services should run, and what the future roadmap looks like for that node.

Playbooks reference these files via variable interpolation (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses. This means a node's IP can change without touching a single playbook — you update `inventory.json` and every downstream reference resolves correctly on the next run.

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads `profile_infra.yaml` and compares each node's **defined** roles and services against **detected** roles and services on the live host. The comparison logic is straightforward:

- If `defined_roles ≠ detected_roles` **or** `defined_services ≠ detected_services` → flag as **`DRIFT`**.
- If both match → flag as **`SYNCED`**.

Each node's status is reported with its full 3-state tuple:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This gives the homelab owner an instant health snapshot — any `DRIFT` node signals that either a manual change was made out-of-band or a playbook run failed to converge.

### Raphael Control Plane Integration

The `lab-runner` Python package (`lab-runner/tools/__init__.py`) maintains a **tool registry** that maps each available tool to its metadata and description. On startup, `reload_registry()` populates the registry, and `build_system_prompt()` generates a structured prompt listing all available tools. This registry is aware of the cluster topology — it reads node configurations and their drift status to build context-aware responses.

The control plane on `ai-master` runs `raphael-web`, which serves as the primary interface. The Sensory & RAG Hub on `orin-nano` runs several supporting services:

- **`raphael-router`** — fast triage routing for incoming requests.
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech pipelines.
- **`raphael-rag`** — RAG (Retrieval-Augmented Generation) pipeline backed by **Qdrant** vector database.
- **OtterWiki** — wiki/knowledge base service.
- **NFS** — Network File System exports for shared storage.

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **human-in-the-loop** gate:

1. **Define** — Update `profile_infra.yaml` with desired role/service changes.
2. **Plan** — Run the relevant playbook in check/dry-run mode to preview changes.
3. **Approve** — Explicitly approve the playbook execution.
4. **Apply** — Ansible converges the target node to the defined state.

There is no automatic halt mechanism. If a playbook encounters an error, it fails gracefully and reports the issue — it does not freeze the cluster or block other nodes. This design choice ensures that a failed deployment on one node never cascades into a cluster-wide outage.

### Address Resolution in Playbooks

Playbooks never hardcode IPs. Instead, they reference inventory variables:

| Variable Pattern | Resolves From | Example Use |
|:---|:---|:---|
| `${INVENTORY.<host>.ip}` | `inventory.json` | SSH connection target |
| Role assignments | `profile_infra.yaml` | Service enable/disable |
| Future roles | `profile_infra.yaml` | Roadmap tracking |

This pattern means adding a new node requires only two changes: add an entry to `inventory.json` and assign its role slot in `profile_infra.yaml`. No playbook edits needed.

### Drift Monitoring

Drift detection runs as part of the `lab-runner` tooling. The `build_system_prompt()` function incorporates cluster state into the Raphael system prompt, so the AI assistant always has current awareness of which nodes are `SYNCED` and which are `DRIFT`. This enables proactive recommendations — if a node shows `DRIFT`, Raphael can suggest running the appropriate convergence playbook.

### Service Topology Summary

| Service | Host | Function |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane UI/API |
| `raphael-router` | `orin-nano` | Fast triage routing |
| `llama-server` | `maynard-Z170N-Gaming-5` | Fast GPU inference |
| `llama-server` | `agx-orin` | Deep reasoning inference |
| Qdrant | `orin-nano` | Primary vector DB |
| Qdrant (mirror) | `agx-orin` | RAG mirror replica |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. No agent software needed on target machines — it uses SSH. |
| **DRIFT** | A status flag meaning a node's actual running state doesn't match its declared desired state. Signals that something changed outside the normal provisioning pipeline. |
| **SYNCED** | A status flag meaning a node's running state matches its declared desired state. The node is healthy and converged. |
| **Cluster 3-State Model** | The pattern of tracking each node across three dimensions: what roles are *defined* (desired), what roles are *detected* (actual), and what roles are *future* (planned). |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings. Used here as the backbone for RAG retrieval. |
| **NFS** | Network File System — a protocol allowing a machine to access files over the network as if they were local. Used for shared storage across cluster nodes

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:43 AM EST.*
