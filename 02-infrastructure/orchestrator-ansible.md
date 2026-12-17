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

The `homelab-iac` repository contains the Ansible playbooks, inventory definitions, and infrastructure profiles that govern the entire cluster. Key components include:

- **`inventory.json`** — The authoritative hostname-to-IP mapping. Every Ansible play references hosts through this file, never by hardcoded address. This is the mechanism that keeps the provisioning layer resilient to network reconfiguration.

- **`profile_infra.yaml`** — Defines the role slot assignments for each node. This file declares what services and roles each node *should* be running (the "defined" state). The 3-state drift detection system compares this against what is actually detected on the node.

- **`ARCHITECTURE.md`** — Documents the cluster topology, role assignments, and design decisions. This file is the human-readable companion to the machine-parseable `profile_infra.yaml`.

### Cluster 3-State Drift Detection

The drift detection logic operates by comparing role and service states for each node. For every host in the inventory, the system evaluates:

1. **Defined roles** — what `profile_infra.yaml` declares the node should run.
2. **Detected roles** — what is actually observed running on the node.
3. **Future roles** — planned or upcoming role assignments not yet active.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as `DRIFT`. When all states match, the node is `SYNCED`. This check is performed programmatically — the `lab-runner` tooling iterates over all nodes in the inventory, compares their role dictionaries, and generates a status report. This means drift is surfaced automatically during system prompt construction and diagnostic queries, not through manual inspection.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node carries the densest service load, acting as the sensory hub for voice interfaces (STT/TTS), the vector database (Qdrant), the RAG pipeline (`raphael-rag`), wiki serving (OtterWiki), and network-attached storage (NFS).

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook execution from `ai-master`. The design principle is strict: **no automatic halt** — the system never stops itself. If a configuration change is needed, it requires a human to trigger the appropriate playbook. This prevents runaway automation from destabilizing the cluster.

### Playbook Workflow

1. **Edit `profile_infra.yaml`** to declare the desired state (new roles, changed service assignments).
2. **Update `inventory.json`** if node addresses or connection parameters have changed.
3. **Run the Ansible playbook** from `ai-master` to push the defined state to target nodes.
4. **Verify drift status** — the 3-state model will report `SYNCED` or `DRIFT` after execution.

### Port & Service Wiring

Service addresses are resolved at runtime through inventory variables. For example, any playbook or service that needs to reach `orin-nano` references `${INVENTORY.orin-nano.ip}` rather than a static IP. This applies across all four nodes:

| Target Node | Address Variable |
|:---|:---|
| `ai-master` | `${INVENTORY.ai-master.ip}` |
| `orin-nano` | `${INVENTORY.orin-nano.ip}` |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| `agx-orin` | `${INVENTORY.agx-orin.ip}` |

### Integration with Raphael Control Plane

The `lab-runner` tooling integrates with the Ansible inventory to build system prompts and diagnostic context. When Raphael needs to understand cluster state, it reads the inventory, evaluates drift, and presents the 3-state architecture summary. This creates a feedback loop: Ansible defines the infrastructure, and Raphael can query whether the infrastructure matches its definition.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions systems using declarative YAML playbooks. It acts as the "hands" that configure servers across the network. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure (servers, networks, services) through machine-readable definition files rather than manual configuration. The `homelab-iac` repo is the homelab's IaC source of truth. |
| **NFS** | Network File System — a protocol that allows a machine to share directories over the network so other machines can read/write files as if they were local. `orin-nano` serves as the NFS provider. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. Powered by Qdrant vector search. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio into text and text into spoken audio, respectively. Both run on `orin-nano`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for running large language models at speed. |
| **Drift** | A state mismatch between what infrastructure *should* be (defined) and what it *actually* is (detected). Drift detection is the mechanism that catches unintended configuration changes. |
| **3-State Model** | The homelab's architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:48 AM EST.*
