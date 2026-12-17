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

The `homelab-iac` repository contains the Ansible playbooks, inventory files, and infrastructure profiles that govern all provisioning. Key components include:

- **`inventory.json`** — The authoritative hostname-to-IP mapping. Every playbook references hosts through this file rather than raw addresses.
- **`profile_infra.yaml`** — Declares role slots (Control Plane, Sensory & RAG Hub, Tier-1, Tier-2), assigns services to each slot, and defines infrastructure profiles used during provisioning.
- **`ARCHITECTURE.md`** — Documents the cluster topology, role assignments, and the 3-state drift detection model.

### Drift Detection (Cluster 3-State Model)

The `lab-runner` tooling evaluates each node across three dimensions:

| State | Meaning |
|:---|:---|
| **Defined** | Roles and services declared in `profile_infra.yaml` |
| **Detected** | Roles and services actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles or services diverge from `detected` ones, the node is flagged `DRIFT`. When they match, it is `SYNCED`. This evaluation is performed programmatically — the `lab-runner` iterates over all nodes, compares defined vs. detected role/service dictionaries, and outputs a status line per host.

### Raphael Service Assignments by Node

| Hostname | Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub with speech processing (STT/TTS), vector database (Qdrant), wiki service (OtterWiki), and network file sharing (NFS).

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Execute** the relevant playbook — changes apply only after explicit playbook approval.
4. **Verify** drift status via the Cluster 3-State evaluation.

No automatic halt mechanism exists. The system is designed for **explicit operator control** — Ansible playbooks must be manually triggered or approved before any state change propagates to cluster nodes.

### Inventory Variable Resolution

Playbooks reference nodes using variable interpolation rather than hardcoded values:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current IP.
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current IP.
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` resolves to that node's IP.
- `${INVENTORY.agx-orin.ip}` resolves to `agx-orin`'s IP.

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), updating `inventory.json` alone propagates the change across all playbooks without further edits.

### Stateless Controller Principle

`ai-master` functions as the Ansible control node but is deliberately kept lightweight. It runs `raphael-web` (the Raphael control plane interface) and hosts the `homelab-iac` repository, but heavy workloads — GPU inference, RAG processing, speech services — are delegated to the other cluster nodes. This separation ensures the provisioning layer remains responsive even under heavy inference load on `maynard-Z170N-Gaming-5` or `agx-orin`.

### Playbook Approval Gate

A critical design constraint: **no automatic halt** occurs during provisioning. If a playbook encounters an unexpected state, it does not pause or roll back automatically. Instead, the operator must review drift reports and explicitly re-run or adjust playbooks. This prevents silent failures but requires active monitoring of cluster state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages infrastructure using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **DRIFT** | A status flag indicating that a node's declared configuration (defined state) does not match what is actually running (detected state). |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what is defined (intended), what is detected (actual), and what is future (planned). |
| **Control Plane** | The node responsible for orchestration, configuration management, and coordination — not heavy computation. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, ports, credentials). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:57 AM EST.*
