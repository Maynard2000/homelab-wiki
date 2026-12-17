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
| `inventory.json` | Host-to-IP mapping, connection params |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the infrastructure profile declares the node should run.
- **Detected roles** — what is actually observed running on the node.
- **Future roles** — planned or upcoming role assignments.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as **`DRIFT`**. When all states match, it is marked **`SYNCED`**. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state before executing any tool or playbook.

### Raphael Tool Registry

The `lab-runner` maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt` function assembles available tools into a prompt, optionally filtered by an `only_tools` list. This ensures the AI controller only invokes tools relevant to the current task, reducing unintended side effects during provisioning.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through the `homelab-iac` repository on `ai-master`. The deployment model enforces a **human-in-the-loop** gate:

1. **Profile update** — Edit `profile_infra.yaml` or `inventory.json` to declare desired state.
2. **Drift check** — Run the 3-state evaluation to compare defined vs. detected roles.
3. **Playbook approval** — Explicitly approve the Ansible playbook before execution. No automatic halt or automatic apply occurs.
4. **Execution** — Ansible runs against target hosts using inventory-resolved addresses.

### Port & Service Wiring

Service addresses are never hardcoded. Each node references its own IP via `${INVENTORY.<hostname>.ip}` variables. This means:

- Playbooks reference hostnames, not IPs.
- IP changes require only an `inventory.json` update.
- No stale references accumulate in role files or task definitions.

### Systemd & Service Management

Services deployed by Ansible (e.g., `raphael-web`, `raphael-router`, `llama-server`) are managed as systemd units on their respective nodes. The Ansible roles handle unit file deployment, enablement, and restart logic as part of playbook execution.

### Playbook Repository Structure

The `~/homelab-iac` repository on `ai-master` contains:

- **Inventory** (`inventory.json`) — node addresses and connection details.
- **Infrastructure profiles** (`profile_infra.yaml`) — role and service definitions.
- **Architecture docs** (`ARCHITECTURE.md`) — canonical reference for the cluster model.
- **Ansible playbooks and roles** — task definitions for provisioning each node's assigned services.

The `lab-runner` Python package sits alongside, providing the drift detection logic and Raphael tool integration that bridges AI-assisted operations with Ansible execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's declared configuration does not match what is actually running. |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what it *should* run (defined), what it *is* running (detected), and what it *will* run (future). |
| **Systemd** | The init system and service manager on most Linux distributions; it starts, stops, and monitors daemons. |
| **IaC** | Infrastructure as Code — managing server and network configuration through code and automation rather than manual setup. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | An Ansible concept — a file or list defining which hosts exist, their addresses, and connection parameters. |
| **Tool Registry** | A mapping of available AI-invocable tools to their metadata, used by the Raphael system to select and execute actions. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:00 AM EST.*
