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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the infrastructure profile declares the node should run.
- **Detected roles** — what is actually observed running on the node.
- **Future roles** — planned or upcoming role assignments.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as `DRIFT`. When they match, the node is `SYNCED`. This produces a structured status report per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael control plane's system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `profile_infra.yaml` file is the authoritative source for these assignments. Role definitions reference inventory variables rather than static addresses, maintaining portability across network changes.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. This is the sole execution point for all provisioning playbooks. The controller is stateless by design — it does not host workloads beyond the Raphael control plane itself.

### Dynamic Address Resolution

All playbooks reference node addresses through inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These variables resolve at playbook runtime from `inventory.json`, eliminating hardcoded IPs and ensuring that infrastructure changes (e.g., DHCP renewals, hardware swaps) require only an `inventory.json` update — not playbook rewrites.

### Change Management Policy

The provisioning system enforces a strict **no automatic halt** policy. Infrastructure changes are never applied automatically. Every modification requires explicit Ansible playbook approval before execution. This prevents unintended service disruptions and ensures that all changes are deliberate and reviewable.

### Drift Detection Integration

The drift detection logic in `lab-runner/tools/__init__.py` runs as part of the Raphael tooling layer. It iterates over all nodes in the inventory, compares defined vs. detected roles and services, and outputs a structured status block. This block is injected into the system prompt via `build_system_prompt()`, giving Raphael contextual awareness of the current cluster state during conversations.

### Playbook Repository Structure

The `homelab-iac` repository contains:

- **Playbooks** — Ansible execution units for provisioning and configuration.
- **`inventory.json`** — dynamic host registry.
- **`profile_infra.yaml`** — role and service definitions.
- **`ARCHITECTURE.md`** — canonical documentation of the infrastructure model.

All provisioning flows through this repository. There is no secondary source of truth.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages infrastructure using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match what is actually detected running on it. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected state — no divergence. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what it's defined to do, what it's detected doing, and what it's planned to do in the future. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible registry of target hosts, their addresses, and connection parameters. |
| **Stateless** | A design principle where a component holds no persistent session data — it can be restarted or replaced without losing context. |
| **`llama-server`** | The inference server process running LLM models on GPU-equipped nodes for text generation tasks. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:45 PM EST.*
