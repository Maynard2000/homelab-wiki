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

The provisioning system relies on a clean separation between **what exists** (inventory) and **what should exist** (profiles):

- **`inventory.json`** — Contains the authoritative list of nodes, their IP addresses (referenced as `${INVENTORY.<hostname>.ip}`), and SSH connection parameters. This file is the dynamic lookup table that all playbooks reference rather than hardcoding addresses.

- **`profile_infra.yaml`** — Defines the desired state for each node: which roles are assigned, which services should run, and what the infrastructure profile looks like. This is the "defined" state against which detected state is compared.

### Drift Detection

The `lab-runner` tooling provides a **drift detection mechanism** that compares each node's state across three dimensions:

1. **Defined roles** — what `profile_infra.yaml` declares the node should run.
2. **Detected roles** — what is actually running on the node.
3. **Future roles** — planned additions not yet applied.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as `DRIFT`. This feeds into the Raphael control plane's awareness of cluster health and can trigger playbook suggestions — but never automatic execution.

### Role Assignment Architecture

Each node occupies a specific **role slot** in the cluster topology:

- **Control Plane** (`ai-master`): Stateless orchestration. Runs `raphael-web` and hosts the Ansible controller.
- **Sensory & RAG Hub** (`orin-nano`): Fast triage routing (`raphael-router`), speech services (`raphael-stt`, `raphael-tts`), vector database (Qdrant), `raphael-rag`, OtterWiki, and NFS exports.
- **Tier-1 Fast Tactician** (`maynard-Z170N-Gaming-5`): Bare-metal GPU inference via `llama-server` for fast code and ops tasks.
- **Tier-2 Deep Strategist** (`agx-orin`): High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, and vision/ML offloading.

## Deployment & Wiring

### Ansible Execution Flow

1. **Trigger**: Manual invocation or Raphael-assisted playbook suggestion (never automatic).
2. **Inventory Resolution**: Ansible reads `inventory.json` to resolve host addresses dynamically.
3. **Profile Application**: `profile_infra.yaml` defines the desired role and service state for each target node.
4. **Drift Check**: Post-deployment, the `lab-runner` tooling compares defined vs. detected state and reports `SYNCED` or `DRIFT`.
5. **Registry Reload**: The tool registry reloads after state changes to ensure the control plane's system prompt reflects current cluster topology.

### Key Integration Points

- The `lab-runner` Python tooling builds system prompts from a sorted registry of available tools, filtered by `only_tools` parameter when needed.
- Node status lines are generated per-host showing drift state, defined roles, detected roles, and future roles.
- All address variables use the `${INVENTORY.<hostname>.ip}` pattern, ensuring that IP changes only require an update to `inventory.json` — no playbook edits needed.

### Operational Notes

- The Ansible controller (`ai-master`) is the **only** node that runs playbooks. All other nodes are targets.
- The system enforces a **human-in-the-loop** model: playbook approval is required before any infrastructure change is applied.
- The `profile_infra.yaml` file is the authoritative definition of what each node's role should be — any discrepancy between this file and reality is surfaced as drift, not silently corrected.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **GPU** | Graphics Processing Unit — specialized hardware used for parallel computation, especially ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **Drift** | A state mismatch between what is *defined* (desired) and what is *detected* (actual) on a node. |
| **SYNCED** | Status indicating defined state matches detected state — no drift. |
| **Control Plane** | The orchestration layer that manages and coordinates other nodes without serving heavy workloads itself. |
| **`inventory.json`** | The dynamic mapping of hostnames to IP addresses and connection details for all cluster nodes. |
| **`profile_infra.yaml`** | The declarative file defining desired roles, services, and infrastructure profiles per node. |
| **`llama-server`** | A lightweight server for running large language model inference, typically GPU-accelerated. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`lab-runner`** | A Python tooling module that builds system prompts, detects drift, and manages the tool registry. |
| **3-State Architecture** | The model where each node is evaluated across defined, detected, and future role states. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:44 PM EST.*
