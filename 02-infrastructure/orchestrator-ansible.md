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

The `lab-runner` tooling evaluates each node's configuration programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the infrastructure profile declares the node should be running.
- **Detected roles** — what is actually observed on the node at runtime.
- **Future roles** — planned or upcoming role assignments not yet active.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged **`DRIFT`**. When all states match, the node is **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds directly into Raphael's context, allowing the AI to identify and report infrastructure inconsistencies without manual inspection.

### Service Assignments

Services are declared per-node in `profile_infra.yaml` and include:

- **`raphael-web`** — the control plane web interface on `ai-master`.
- **`raphael-router`** — fast triage routing on `orin-nano`.
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech on `orin-nano`.
- **`raphael-rag`** — RAG pipeline with Qdrant vector store on `orin-nano`.
- **`llama-server`** — GPU inference server on both `maynard-Z170N-Gaming-5` (fast tasks) and `agx-orin` (deep reasoning).
- **OtterWiki** — knowledge base served from `orin-nano`.
- **NFS** — network file sharing from `orin-nano`.

### Dynamic Address Resolution

All playbooks reference nodes by hostname variable rather than literal IP. The pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This eliminates stale-reference bugs when hardware is replaced or IPs change via DHCP.

---

## Deployment & Wiring

### Ansible Execution Model

Ansible runs exclusively from `ai-master`. The workflow follows a strict approval gate:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` with desired state changes.
2. **Plan** — Run the relevant playbook in check/dry-run mode to preview changes.
3. **Approve** — Explicitly trigger execution; no automatic halt or auto-apply occurs.
4. **Execute** — Ansible applies roles and services to target nodes.
5. **Verify** — Drift detection re-evaluates all nodes; `SYNCED` status confirms success.

### Playbook Repository Structure

The `~/homelab-iac` repository on `ai-master` contains:

- **Playbooks** — top-level orchestration scripts for cluster-wide or per-node provisioning.
- **Roles** — Ansible roles encapsulating service installation, configuration, and systemd unit management.
- **Inventory** — `inventory.json` as the machine-readable host registry.
- **Profile** — `profile_infra.yaml` as the declarative infrastructure blueprint.

### Integration with Lab Runner

The `lab-runner` Python tooling imports node configuration from the same inventory and profile files. It builds system prompts that include the Cluster 3-State architecture report, giving Raphael real-time awareness of infrastructure health. The `reload_registry()` function ensures the tool picks up configuration changes without restart.

### Key Design Principles

- **No hardcoded IPs** — all addresses resolve from inventory variables.
- **No automatic halt** — changes require explicit playbook approval.
- **Stateless controller** — `ai-master` orchestrates but does not run heavy workloads.
- **Drift as signal** — `DRIFT` flags surface configuration mismatches for human review.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's defined (expected) configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag confirming that a node's defined and detected states are in agreement. |
| **NFS** | Network File System — a protocol allowing remote systems to access files over a network as if locally attached. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that retrieves relevant documents from a knowledge base before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Systemd** | The init system and service manager on modern Linux distributions; manages how services start, stop, and restart. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible script (YAML) that defines automation tasks to run on target hosts. |
| **Role** | In Ansible, a packaged set of tasks, templates, and variables that can be applied to hosts. In this context, also refers to a node's assigned function in the cluster. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:23 PM EST.*
