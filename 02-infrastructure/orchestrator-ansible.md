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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.orin-nano.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node *should* be running.
2. **Detected Roles** — what is actually observed on the node at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state during conversations.

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **Qdrant** — vector database
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — Tier-1 for fast code/ops tasks, Tier-2 for high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. Playbooks reference inventory variables rather than static IPs, so deployment is portable across network changes.

### Execution Model

- **No automatic halt** — the system never stops itself. All infrastructure changes require explicit Ansible playbook approval before execution.
- **Stateless controller** — `ai-master` runs the control plane and playbook repo but is not a workload target.
- **Dynamic resolution** — addresses and specs come from `inventory.json` and `profile_infra.yaml` at runtime, not at write time.

### Drift Monitoring Integration

The `lab-runner` tools package (`lab-runner/tools/__init__.py`) loads the node registry via `reload_registry()` and builds system prompts that include the Cluster 3-State architecture summary. This means drift status is surfaced directly to the AI assistant during operational queries, enabling conversational infrastructure monitoring.

### Playbook Repository Structure

The `homelab-iac` repository contains:

- Playbooks for provisioning and configuring each node role
- `ARCHITECTURE.md` as the canonical reference document
- Integration with `profile_infra.yaml` for role slot definitions (referenced in `lab-runner/SKILLS.md`)

All provisioning actions flow through this repository, making it the auditable change log for the entire homelab infrastructure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing server configurations through code and version control rather than manual setup. |
| **DRIFT** | A status flag indicating that a node's *declared* configuration doesn't match what's *actually running* — something has changed unexpectedly. |
| **SYNCED** | A status flag confirming that a node's declared and detected configurations match — everything is as expected. |
| **Cluster 3-State Model** | The provisioning pattern of tracking each node's defined roles (what it should be), detected roles (what it is), and future roles (what it will become). |
| **`inventory.json`** | The Ansible inventory file mapping hostnames to IP addresses and SSH connection details. |
| **`profile_infra.yaml`** | A YAML file defining which roles and services each node should run, serving as the infrastructure blueprint. |
| **`llama-server`** | A lightweight server for running large language models locally on GPU hardware. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running user workloads. |
| **Stateless Controller** | A design principle where the management node holds no persistent workload state, making it easy to rebuild or replace. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:52 AM EST.*
