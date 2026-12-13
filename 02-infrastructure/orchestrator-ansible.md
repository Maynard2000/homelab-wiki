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

The provisioning system relies on a clean separation between **what exists** (inventory) and **what should exist** (profile). This two-file approach prevents configuration sprawl:

- **`inventory.json`** is the live registry. Each host entry maps a hostname to its IP address, SSH connection details, and any host-specific variables. The `lab-runner` tooling reads this file at runtime via `reload_registry()` to build the current cluster state snapshot.
- **`profile_infra.yaml`** declares the desired state — which roles each node should hold, which services are assigned, and what infrastructure profile applies. Role slots like `th0` are referenced here and resolved at playbook execution time.

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates every node across three dimensions:

| State | Meaning |
|:---|:---|
| `defined` | Roles/services declared in `profile_infra.yaml` |
| `detected` | Roles/services actually found running on the node |
| `future` | Planned roles not yet assigned |

When `defined` diverges from `detected` for either roles or services, the node is flagged **`DRIFT`**. When they match, it is **`SYNCED`**. This evaluation runs programmatically — the `lab-runner` iterates over all nodes in the inventory, compares the `roles` and `services` dictionaries, and emits a status line per host. This feeds directly into the Raphael system prompt so the AI assistant always knows the current cluster topology.

### Service Assignments by Node

Each role slot carries specific service responsibilities:

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML offload |

### Address Resolution

All addresses use variable interpolation (e.g., `${INVENTORY.ai-master.ip}`) rather than hardcoded values. This ensures that if a node's IP changes, only `inventory.json` needs updating — every playbook, service config, and tool reference resolves automatically.

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller runs exclusively on `ai-master`. Playbooks in `~/homelab-iac` are executed manually or on-demand — there is no automatic scheduling or automatic halt mechanism. Every infrastructure change requires explicit playbook approval, making the system **human-in-the-loop by design**.

### Playbook Flow

1. **Inventory load** — Ansible reads `inventory.json` to discover target hosts and connection parameters.
2. **Profile resolution** — `profile_infra.yaml` is parsed to determine which roles and services each host should carry.
3. **Role application** — Ansible roles are applied to each target node, configuring services, packages, and system settings.
4. **Drift check** — Post-execution, the `lab-runner` tooling re-evaluates all nodes and reports `SYNCED` or `DRIFT` status.

### Integration with Raphael

The `lab-runner` Python package (`lab-runner/tools/__init__.py`) loads the registry at import time via `reload_registry()`. It builds a system prompt that includes the full Cluster 3-State architecture snapshot, giving Raphael real-time awareness of cluster health. The `build_system_prompt()` function assembles tool descriptions and cluster state into a single prompt string used by the Raphael control plane.

### Key Design Principles

- **Stateless controller**: `ai-master` orchestrates but does not run heavy workloads.
- **No hardcoded IPs**: All addresses resolve from `inventory.json` variables.
- **Explicit approval**: No automatic halts or unattended changes.
- **Drift visibility**: Every node's state is continuously evaluated and reported.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **Cluster 3-State Model** | A monitoring pattern where each node is tracked across three dimensions: what roles are *defined* (desired), *detected* (actual), and *future* (planned). |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match what is actually running — something has changed or diverged. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected state — everything is as expected. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **STT / TTS** | Speech-to-Text (converting voice to words) and Text-to-Speech (converting words to voice). |
| **GPU** | Graphics Processing Unit — a specialized chip used for parallel computation, commonly used for AI inference. |
| **SSH** | Secure Shell — a protocol for securely connecting to and controlling a remote computer. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for configuration files. |
| **Playbook** | An Ansible file containing a list of tasks and instructions to automate on target nodes. |
| **Registry** | In this context, the in-memory dictionary loaded by `lab-runner` that holds all node and tool metadata. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:25 PM EST.*
