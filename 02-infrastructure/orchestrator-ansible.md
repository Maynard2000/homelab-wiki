# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit [Ansible](/glossary#ansible) playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

## Configuration & Components

### Inventory & Profile Files

The `inventory.json` file is the authoritative address registry. Each node entry maps a hostname to its IP address and SSH connection parameters. Playbooks reference addresses via variable interpolation — for example, `${INVENTORY.ai-master.ip}` — rather than literal IPs. This ensures that if a node's address changes, only `inventory.json` needs updating.

The `profile_infra.yaml` file defines the **role slot architecture**. Each node is assigned a role slot (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist) with associated service bindings. This file is the single place where role-to-service mappings are declared, including which services run on which nodes and what their responsibilities are.

### Cluster 3-State Drift Detection

The provisioning system evaluates every node against three states:

1. **Defined roles** — what the profile says the node *should* be running.
2. **Detected roles** — what the node is *actually* running.
3. **Future roles** — planned or upcoming role assignments.

The drift detection logic compares defined vs. detected roles and services. If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This check runs as part of the lab-runner tooling, which iterates over all nodes in the inventory and produces a status report per host.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through the `homelab-iac` repository on `ai-master`. The Ansible controller executes playbooks that target nodes defined in `inventory.json`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Any change — whether a service restart, role reassignment, or configuration update — requires explicit playbook approval before execution.

### Playbook Structure

The `homelab-iac` repository contains playbooks that reference `profile_infra.yaml` for role definitions. Playbooks do not hardcode node addresses; instead they resolve them dynamically through the inventory variable pattern (`${INVENTORY.<hostname>.ip}`). This means playbooks are portable across IP changes and environment migrations.

### Drift Detection in Practice

The drift detection is implemented in the lab-runner tooling (`lab-runner/tools/__init__.py`). For each node in the inventory, the system:

1. Reads the `roles` and `services` dictionaries from the node configuration.
2. Compares `defined` vs. `detected` values for both roles and services.
3. Outputs a status line per node: hostname, drift status (`DRIFT` or `SYNCED`), and the three role states.

This produces a cluster-wide architecture snapshot that can be reviewed before any remediation playbooks are run.

### Wiring Summary

| Component | Location | Purpose |
|:---|:---|:---|
| `homelab-iac` repo | `ai-master:~/homelab-iac` | Playbooks & IaC source of truth |
| `inventory.json` | `homelab-iac` repo | Hostname → IP mapping |
| `profile_infra.yaml` | `homelab-iac` repo | Role slots & service bindings |
| Drift detection | `lab-runner/tools/` | 3-state comparison per node |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected state — no drift. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what it *should* be (defined), what it *is* (detected), and what it will *become* (future). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible file (`inventory.json`) that lists all managed nodes and their connection details. |
| **Profile** | The YAML file (`profile_infra.yaml`) that declares which roles and services belong to each node. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:52 PM EST.*
