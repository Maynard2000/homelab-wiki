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
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the infrastructure profile says the node *should* run.
- **`roles.detected`** — what is *actually* running on the node.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as **`DRIFT`**. When all defined and detected states align, the node is marked **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This mechanism ensures the Raphael control plane always has an accurate, real-time view of cluster state without manual auditing.

### Service Assignments

Services are declared per-node in `profile_infra.yaml` and deployed via Ansible roles. Key service mappings include:

- **`raphael-web`** — the Raphael control plane UI and API, running on `ai-master`.
- **`raphael-router`** — fast triage routing, running on `orin-nano`.
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech services on `orin-nano`.
- **`raphael-rag`** — retrieval-augmented generation with Qdrant vector store on `orin-nano`.
- **`llama-server`** — LLM inference server, deployed on both `maynard-Z170N-Gaming-5` (Tier-1) and `agx-orin` (Tier-2).

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning follows a **playbook-approval workflow**:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` with desired state changes.
2. **Review** — Drift detection flags any divergence between defined and detected states.
3. **Execute** — Run the relevant Ansible playbook from `ai-master` to reconcile.
4. **Verify** — Re-run drift detection to confirm `SYNCED` status.

No automatic halt or rollback occurs — the system requires explicit human approval before any playbook execution. This design prevents unintended service disruptions while maintaining full reproducibility.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — top-level Ansible playbooks for each provisioning task.
- **Roles** — reusable Ansible roles for service deployment and configuration.
- **Inventory** — `inventory.json` for dynamic host resolution.
- **Profiles** — `profile_infra.yaml` for role and service definitions.

### Network & Connectivity

All nodes communicate over the local network. SSH connectivity is managed through Ansible's connection plugins, with host details resolved from `inventory.json`. The NFS service on `orin-nano` provides shared storage accessible by other cluster nodes.

### Integration with Raphael Control Plane

The `lab-runner` system prompt builder ingests the cluster state report and injects it into Raphael's context. This means the AI assistant always knows the current state of every node — whether it's `SYNCED` or `DRIFT` — and can reason about infrastructure decisions with full awareness of the live topology.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, deploying, and orchestrating software across servers using YAML-based playbooks. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). Signals that changes are needed. |
| **NFS** | Network File System — a protocol allowing a node to share storage directories that other nodes can mount and access over the network. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings, powering the RAG (Retrieval-Augmented Generation) pipeline. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — the node is in its desired state. |
| **STT** | Speech-to-Text — converting spoken audio into written text, used for voice input processing. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **SSH** | Secure Shell — a protocol for securely accessing and executing commands on remote machines over a network. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks or roles to execute on target hosts, forming the unit of automation. |
| **Role** | In Ansible, a reusable package of tasks, variables, and templates that can be applied to multiple hosts for consistent configuration. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:38 PM EST.*
