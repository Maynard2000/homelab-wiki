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

The `homelab-iac` repository contains the Ansible playbooks, inventory definitions, and infrastructure profiles that govern all provisioning. Key components include:

- **`inventory.json`** — The authoritative hostname-to-IP mapping. Every node in the cluster is listed here with its connection details. This file is the single resolution point for all network addressing across playbooks.
- **`profile_infra.yaml`** — Defines the role slot assignments, service bindings, and infrastructure profiles for each node. This is where you declare what a node *should* be running.
- **`ARCHITECTURE.md`** — Documents the cluster topology, role slot definitions, and the 3-state evaluation model.

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — What the node is declared to do in `profile_infra.yaml`.
2. **Detected Roles** — What the node is actually running, discovered at evaluation time.
3. **Future Roles** — Planned or upcoming role assignments not yet active.

The `lab-runner` tooling reads node configurations and compares defined versus detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as `DRIFT`. When they match, the node is `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael control plane's system prompt, giving the AI awareness of infrastructure state without manual intervention.

### Stateless Controller Design

The `ai-master` node is deliberately kept lightweight. It runs `raphael-web` (the Raphael control plane) and hosts the `homelab-iac` repository, but does not run inference workloads or heavy services. This separation ensures the Ansible controller remains responsive and that provisioning operations are never blocked by workload contention.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The execution model enforces a strict approval gate:

- **No automatic halt** — The system never stops itself. Changes are never applied without explicit playbook invocation.
- **Explicit approval required** — Every provisioning action requires a deliberate Ansible playbook run. This prevents unintended state changes.

### Address Resolution

All playbooks reference nodes by hostname variable rather than hardcoded IP. The pattern is:

```
${INVENTORY.<hostname>.ip}
```

This means if a node's IP changes, you update `inventory.json` once, and every playbook, service config, and cross-node reference resolves correctly on the next run.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Drift Evaluation in Practice

The `lab-runner` Python tooling (`tools/__init__.py`) iterates over all nodes in the inventory, reads their role and service definitions, and produces the 3-state architecture summary. This summary is injected into the Raphael system prompt via `build_system_prompt()`, ensuring the AI assistant always has current infrastructure awareness.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **DRIFT** | A status flag indicating a node's defined configuration does not match its detected running state. |
| **SYNCED** | A status flag indicating a node's defined and detected configurations match. |
| **3-State Model** | The architecture pattern evaluating each node's defined roles, detected roles, and future roles. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | The inference server process running LLM models on GPU-equipped nodes. |
| **`inventory.json`** | The central file mapping all hostnames to IP addresses and connection parameters. |
| **`profile_infra.yaml`** | The file defining role slots, service assignments, and infrastructure profiles per node. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:48 AM EST.*
