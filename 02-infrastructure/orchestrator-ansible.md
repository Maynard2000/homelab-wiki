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
| Control Plane | `ai-master` | Raphael control plane, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router, STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision |

## Configuration & Components

### Inventory & Profile Files

The provisioning system relies on a clean separation between **what exists** (inventory) and **what should exist** (profile). This two-file pattern eliminates ambiguity:

- **`inventory.json`** is the ground truth for connectivity. Each node entry maps a hostname to its IP address, SSH credentials, and any connection-specific parameters. Playbooks reference nodes by hostname, never by raw IP, so address changes only require a single inventory update.
- **`profile_infra.yaml`** declares the desired state. It defines role slots (e.g., "Control Plane", "Sensory & RAG Hub"), assigns services to each slot, and specifies infrastructure profiles that Ansible uses to configure each target.

Address variables in the architecture documentation use the pattern `${INVENTORY.<hostname>.ip}`, ensuring all references resolve at runtime from the inventory file rather than being baked into playbooks or documentation.

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node against a three-state model:

1. **Defined Roles** — what `profile_infra.yaml` declares the node should be running.
2. **Detected Roles** — what the node is actually running (gathered via Ansible fact collection or runtime inspection).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Each node is tagged with a status:

- **`SYNCED`** — defined roles match detected roles exactly, and defined services match detected services.
- **`DRIFT`** — any mismatch between defined and detected states triggers this flag.

This drift detection runs as part of the `lab-runner` system prompt builder, which iterates over all nodes, compares `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected`, and outputs a status line per host. This gives the Raphael control plane real-time awareness of infrastructure health without manual auditing.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML offload |

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook execution from `ai-master`. The system enforces a **no automatic halt** policy — meaning the infrastructure will never freeze or block due to a failed state check. Instead, drift is reported and flagged, but remediation requires a deliberate playbook run.

The workflow is:

1. **Update `profile_infra.yaml`** to reflect the desired state change.
2. **Update `inventory.json`** if new nodes are added or addresses change.
3. **Run the relevant Ansible playbook** from `~/homelab-iac` on `ai-master`.
4. **Verify drift status** — the 3-state model will report `SYNCED` or `DRIFT` after the run.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains all playbooks, roles, and supporting files. It is the canonical IaC (Infrastructure as Code) source. The repository is structured so that:

- Playbooks reference hostnames from `inventory.json` rather than hardcoded IPs.
- Role assignments and service configurations are driven by `profile_infra.yaml`.
- No playbook contains environment-specific values that would break across nodes.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling integrates directly with the Ansible-managed infrastructure. The `build_system_prompt` function in `lab-runner/tools/__init__.py` loads the node registry, evaluates drift status for each node, and injects the current cluster state into Raphael's system prompt. This means the AI control plane always has an accurate, real-time picture of which nodes are `SYNCED` and which are experiencing `DRIFT`, enabling it to make informed decisions about workload routing and infrastructure awareness.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing infrastructure using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined (desired) state does not match its detected (actual) state. Signals that configuration has diverged. |
| **SYNCED** | A status flag indicating that a node's defined state and detected state are in agreement. The node matches its intended configuration. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Raphael** | The AI control plane system that orchestrates the homelab, comprising `raphael-web`, `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag`. |
| **Qdrant** | A vector database used for RAG (Retrieval-Augmented Generation) workloads, deployed on `orin-nano` and mirrored on `agx-orin`. |
| **NFS** | Network File System — a protocol for shared file access across networked machines, hosted on `orin-nano`. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a knowledge retrieval system (like Qdrant) to ground responses in real data. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — services for voice input and output, running on `orin-nano`. |
| **GPU Inference** | Running AI model predictions on a Graphics Processing Unit for faster computation, handled by `llama-server` on `maynard` and `agx-orin`. |
| **Playbook** | An Ansible YAML file that defines a set of tasks or roles to execute on target

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:25 PM EST.*
