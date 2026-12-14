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

## Configuration & Components

### Inventory & Profile Files

The two-file pattern is the backbone of dynamic configuration. `inventory.json` provides the Ansible inventory — hostnames, IPs, SSH connection parameters, and group memberships. `profile_infra.yaml` layers on top with role definitions, service mappings, and infrastructure profiles per node. Together they eliminate the need for hardcoded addresses anywhere in the playbook tree.

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads the node configuration and compares **defined roles/services** against **detected roles/services** for each host. The logic is straightforward:

- If `roles.defined ≠ roles.detected` **or** `services.defined ≠ services.detected`, the node is flagged `DRIFT`.
- If both match, the node is flagged `SYNCED`.

Each node's status line includes its `defined_roles`, `detected_roles`, and `future_roles`, giving a complete picture of current and planned state. This drift report feeds into the Raphael system prompt via `build_system_prompt()`, so the AI assistant always has real-time awareness of infrastructure state.

### Role Assignments in Detail

| Hostname | Defined Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub with speech processing, vector database, wiki, and network file sharing. The two GPU nodes split inference duties: `maynard-Z170N-Gaming-5` handles fast tactical tasks while `agx-orin` handles deep, high-context strategic reasoning.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **`ARCHITECTURE.md`** — documents the cluster topology, role slots, and address variable conventions (e.g., `${INVENTORY.ai-master.ip}`).
- **`inventory.json`** — the Ansible inventory file.
- **`profile_infra.yaml`** — infrastructure profiles and role definitions.

Address variables follow the pattern `${INVENTORY.<hostname>.ip}`, ensuring all references resolve at runtime rather than at commit time.

## Deployment & Wiring

### Execution Model

Ansible runs exclusively from `ai-master`. There is no distributed controller setup — a single control plane pushes configuration to all target nodes. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Any infrastructure change requires explicit playbook approval and execution by the operator.

### Drift Reporting Pipeline

1. `lab-runner` reads node configs from the inventory and profile files.
2. For each host, it compares defined vs. detected roles and services.
3. Status lines are assembled into a **Cluster 3-State Architecture** section.
4. This section is injected into the Raphael system prompt via `build_system_prompt()`.
5. The AI assistant can then reason about infrastructure state and suggest remediation.

### Key Design Decisions

- **Stateless controller**: `ai-master` runs Raphael and Ansible but avoids heavy workloads, keeping the control plane responsive.
- **Dynamic resolution**: No IPs are hardcoded. All addresses flow through `inventory.json` and `profile_infra.yaml`.
- **Explicit approval**: No automatic halts or self-modifying infrastructure changes. Every playbook run is operator-initiated.
- **Drift visibility**: The 3-state model (defined / detected / future) gives continuous awareness of what *is*, what *should be*, and what *will be*.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that fetches relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to share files/directories over the network so other machines can mount them. |
| **STT** | Speech-to-Text — converting spoken audio into written text (used by `raphael-stt`). |
| **TTS** | Text-to-Speech — converting written text into spoken audio (used by `raphael-tts`). |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, used here for AI inference. |
| **ML** | Machine Learning — a branch of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag meaning a node's *defined* configuration doesn't match its *detected* (actual) configuration. |
| **SYNCED** | A status flag meaning a node's defined and detected configurations match — no action needed. |
| **3-State Model** | The Cluster architecture pattern tracking each node's **defined roles** (intended), **detected roles** (actual), and **future roles** (planned). |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in the RAG pipeline. |
| **Playbook** | An Ansible YAML file defining a set of tasks to run on target hosts. |
| **Control Plane** | The node responsible for orchestration and management rather than workload execution. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:50 AM EST.*
