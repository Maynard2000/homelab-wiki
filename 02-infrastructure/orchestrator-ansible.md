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

- **`inventory.json`** — The authoritative hostname-to-IP mapping. All playbooks reference nodes by hostname variable rather than raw IP, making the system resilient to network reconfiguration.
- **`profile_infra.yaml`** — Declares role slots per node, service bindings, and infrastructure metadata. This file is the single place where role assignments are defined and reviewed.
- **`ARCHITECTURE.md`** — Documents the cluster topology, role slot assignments, and address variable conventions.

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three states:

1. **Defined Roles** — What the `profile_infra.yaml` declares a node *should* run.
2. **Detected Roles** — What the node is *actually* running at evaluation time.
3. **Future Roles** — Planned or upcoming role assignments not yet active.

The `lab-runner` tooling programmatically compares defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as `DRIFT`. When they match, the node is `SYNCED`. This comparison is built into the system prompt generation pipeline, giving Raphael real-time awareness of infrastructure state.

### Role Assignments in Detail

| Hostname | Defined Role | Key Services |
|:---|:---|:---|
| `ai-master` | Control Plane | `raphael-web`, Ansible |
| `orin-nano` | Sensory & RAG Hub | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | Tier-1 Fast Tactician | `llama-server` (fast code & ops) |
| `agx-orin` | Tier-2 Deep Strategist | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `orin-nano` node carries the densest service load, acting as the sensory gateway for voice (STT/TTS), retrieval-augmented generation (Qdrant + `raphael-rag`), wiki serving (OtterWiki), and network-attached storage (NFS). The two GPU nodes split inference work by context depth: `maynard` handles fast tactical tasks, while `agx-orin` handles long-context strategic reasoning.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Edit** — Update `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Review** — Changes are reviewed before execution; no automatic halt or auto-apply occurs.
3. **Execute** — Run the relevant Ansible playbook from `~/homelab-iac` on the control plane.
4. **Verify** — The 3-state drift check confirms whether nodes are `SYNCED` or `DRIFT` after execution.

### Address Resolution

All node addresses use inventory variable syntax:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These variables resolve at playbook runtime from `inventory.json`, eliminating hardcoded IPs. If a node's IP changes, only `inventory.json` needs updating — all playbooks and profiles inherit the new address automatically.

### Drift Detection Pipeline

The drift detection logic lives in the `lab-runner` Python tooling. It iterates over all nodes in the inventory, compares `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected`, and outputs a status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into Raphael's system prompt via `build_system_prompt()`, ensuring the AI assistant always has current infrastructure awareness without manual status checks.

### Design Principles

- **Stateless controller**: `ai-master` orchestrates but does not run heavy workloads.
- **No automatic halt**: Infrastructure changes never trigger automatic shutdowns; explicit playbook approval is required.
- **Dynamic resolution**: All addresses and specs come from `inventory.json` and `profile_infra.yaml` — never hardcoded.
- **Single source of truth**: The `homelab-iac` repo is the canonical definition of desired infrastructure state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network as if they were local disks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — the broader field of training models to recognize patterns and make predictions. |
| **DRIFT** | A status flag meaning a node's actual configuration differs from what the infrastructure profile declares it should be. |
| **SYNCED** | A status flag meaning a node's actual configuration matches its declared profile — no action needed. |
| **Cluster 3-State Model** | The provisioning pattern of tracking each node's *defined* roles (desired), *detected* roles (actual), and *future* roles (planned). |
| **Inventory Variables** | Dynamic references like `${INVENTORY.hostname.ip}` that resolve at runtime

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:43 AM EST.*
