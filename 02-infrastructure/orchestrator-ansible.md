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

### Core Repository Structure

The `homelab-iac` repository contains the Ansible playbooks, inventory definitions, and infrastructure profiles that govern all node provisioning. Key components include:

- **`inventory.json`** — The canonical host registry. Each entry maps a hostname to its IP address, SSH connection parameters, and group memberships. This file is the single lookup table for all network addressing across the cluster.
- **`profile_infra.yaml`** — The role-slot definition file. It declares which services and roles are assigned to each node, including both current (`defined`) and planned (`future`) assignments. This file drives the 3-state drift detection logic.
- **`ARCHITECTURE.md`** — Documents the architectural intent, role slots, and design decisions for the provisioning layer.

### Drift Detection Logic

The `lab-runner` tooling implements the Cluster 3-State evaluation. For each node, the system compares:

1. **Defined roles** — what `profile_infra.yaml` declares the node should run.
2. **Detected roles** — what is actually observed running on the node.
3. **Future roles** — planned or staged role assignments not yet active.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as `DRIFT`. Otherwise it is `SYNCED`. This evaluation runs as part of the `lab-runner` system prompt builder, producing a structured status report for each node.

### Service Assignments by Node

| Hostname | Services & Roles |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `orin-nano` node carries the densest service load, acting as the sensory hub for voice interfaces (STT/TTS), the vector database (Qdrant), the RAG pipeline (`raphael-rag`), wiki serving (OtterWiki), and network-attached storage (NFS).

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook execution on `ai-master`. The system enforces a **no-automatic-halt** policy — infrastructure changes are never triggered by automated monitoring or alerting. Instead, drift detection surfaces discrepancies, and a human operator must approve and run the appropriate playbook to reconcile state.

### Playbook Workflow

1. **Inventory resolution** — Ansible reads `inventory.json` to resolve all target hosts and connection details.
2. **Profile loading** — `profile_infra.yaml` is parsed to determine role assignments and service expectations for each node.
3. **Playbook execution** — Targeted playbooks apply configuration changes to specific nodes or groups.
4. **Drift re-evaluation** — After execution, the 3-state model re-checks defined vs. detected state to confirm `SYNCED` status.

### Key Design Principles

- **Stateless controller**: `ai-master` runs the Ansible control plane but is not a workload target. This isolates provisioning from runtime.
- **Dynamic addressing**: All IPs resolve from `inventory.json` variables. No playbook contains hardcoded addresses.
- **Explicit approval**: No automatic remediation. Drift is reported, not auto-corrected.
- **Role-slot abstraction**: Nodes are identified by their functional role (Control Plane, Sensory Hub, Tier-1, Tier-2) rather than hardware identity, enabling hardware swaps without playbook rewrites.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol for accessing files over a network as if they were locally attached. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) configuration. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Role Slot** | A functional designation assigned to a node (e.g., "Control Plane", "Tier-1 Fast Tactician") that defines its responsibilities within the cluster. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible registry of all managed hosts, their addresses, and connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:05 PM EST.*
