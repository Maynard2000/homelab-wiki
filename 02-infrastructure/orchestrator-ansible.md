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

The two-file system eliminates static configuration drift:

- **`inventory.json`** provides hostname-to-IP mapping and SSH connection parameters. Playbooks reference addresses via `${INVENTORY.<hostname>.ip}` variables rather than literal IPs.
- **`profile_infra.yaml`** declares role slots (e.g., `DIR-008`), service bindings, and infrastructure profiles per node. This is where you assign which node fulfills which architectural role.

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, it compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned roles not yet activated.

If `defined` diverges from `detected` (for either roles or services), the node is flagged `DRIFT`. Otherwise it's `SYNCED`. This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI awareness of infrastructure state in real time.

### Key Services by Node

| Service | Host | Function |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane UI/API |
| `raphael-router` | `orin-nano` | Fast triage routing |
| `raphael-stt` / `tts` | `orin-nano` | Speech-to-text / text-to-speech |
| `raphael-rag` | `orin-nano` | RAG pipeline + Qdrant vector DB |
| `llama-server` | `maynard-Z170N-Gaming-5` | Fast GPU inference (code/ops) |
| `llama-server` | `agx-orin` | Deep reasoning, high-context |

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` against the inventory defined in `inventory.json`. The workflow is:

1. **Define intent** in `profile_infra.yaml` — assign roles and services to nodes.
2. **Run playbook** — explicit execution only; no automatic halt or auto-remediation.
3. **Drift check** — the `lab-runner` tools compare defined vs. detected state and report `SYNCED` or `DRIFT`.

### Address Resolution

Playbooks never hardcode IPs. All references use the variable pattern `${INVENTORY.<hostname>.ip}`, resolved at runtime from `inventory.json`. This means IP changes require only a single-file update rather than playbook edits.

### Safety Guarantees

- **No automatic halt** — the system will never stop itself. Changes to infrastructure state require explicit human approval via playbook execution.
- **Stateless controller** — `ai-master` runs the control plane and Ansible but is not burdened with inference or storage workloads.
- **Dynamic resolution** — eliminates stale references by resolving all addresses and specs at runtime.

### Integration with Raphael

The drift detection output feeds into `build_system_prompt()` in `lab-runner/tools/__init__.py`, which constructs the AI's context window. This means Raphael always knows the current cluster topology and can reason about infrastructure state when answering queries or planning actions.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning and configuration management. Uses YAML playbooks to define desired system state. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network as if locally mounted. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **Drift** | A state mismatch between what's *defined* (intended) and what's *detected* (actual) on a node. |
| **SYNCED** | Status indicating defined and detected states match — no action needed. |
| **3-State Model** | The architecture pattern tracking each node's `defined`, `detected`, and `future` roles simultaneously. |
| **Playbook** | An Ansible file (YAML) defining a sequence of tasks to execute against target hosts. |
| **Control Plane** | The node responsible for orchestration, decision-making, and coordination — not heavy data workloads. |
| **LLM** | Large Language Model — the AI model class powering inference via `llama-server`. |
| **ML** | Machine Learning — the broader field of algorithms that learn patterns from data. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:17 AM EST.*
