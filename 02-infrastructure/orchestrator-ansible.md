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

The `homelab-iac` repository contains the Ansible playbooks, inventory files, and infrastructure profiles that govern all node provisioning. Key components include:

- **`inventory.json`** — The dynamic host registry. Each entry maps a hostname to its current IP, SSH credentials, and connection parameters. This file is the authoritative source for all network addressing across the cluster.
- **`profile_infra.yaml`** — The role-slot definition file. It declares which services and roles belong to each node, including service assignments like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server`. Role slots are structured with `defined`, `detected`, and `future` states to enable drift detection.
- **`ARCHITECTURE.md`** — Documents the cluster topology, role assignments, and design decisions. This file is referenced by the Raphael control plane for context-aware responses.

### Drift Detection

The `lab-runner` tooling implements a **3-state drift check** by comparing each node's `defined` roles/services against its `detected` roles/services. The logic iterates over all nodes in the registry:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node is reported with its current drift status, defined roles, detected roles, and future roles. This enables the Raphael control plane to surface infrastructure discrepancies proactively — if a service is defined in `profile_infra.yaml` but not detected running on the target node, it is flagged as `DRIFT` and can be remediated via an explicit playbook run.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub with speech processing, vector database, wiki, and network file sharing responsibilities.

---

## Deployment & Wiring

### Playbook Execution Model

All provisioning changes flow through Ansible playbooks executed from `ai-master`. The execution model enforces a **manual approval gate** — no playbook runs automatically. This means:

1. **Changes are authored** in the `homelab-iac` repository (playbooks, inventory updates, profile edits).
2. **Changes are reviewed** and explicitly approved before execution.
3. **Playbooks are run** from the `ai-master` control plane, targeting specific nodes via inventory variables.
4. **Drift is re-evaluated** after execution to confirm `SYNCED` state.

### Address Resolution

All node addresses use the `${INVENTORY.<hostname>.ip}` variable pattern, resolved at runtime from `inventory.json`. This eliminates hardcoded IPs from playbooks and ensures that network changes (e.g., DHCP renewals, IP reassignments) are picked up automatically on the next playbook run.

### Integration with Raphael Control Plane

The `lab-runner` tooling reads the infrastructure registry and builds system prompts that include the Cluster 3-State Architecture summary. This allows the Raphael AI to understand current infrastructure state, including drift status, when answering operational questions. The registry is reloaded dynamically via `reload_registry()`, ensuring the control plane always reflects the latest known state.

### Key Design Principles

- **Stateless controller**: `ai-master` orchestrates but does not run heavy workloads.
- **Dynamic addressing**: No hardcoded IPs; all resolution via `inventory.json`.
- **Explicit approval**: No automatic halts or automatic playbook execution.
- **Drift visibility**: Every node reports `SYNCED` or `DRIFT` status for continuous monitoring.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to share files/directories over the network so other nodes can mount and access them remotely. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — the process of converting spoken audio into written text, used here for voice input processing. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output, used here for voice responses. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of three words (e.g., RAG, NFS). |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is), signaling a discrepancy needing remediation. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — the node is in its expected state. |
| **3-State Model** | The Cluster architecture pattern where each node tracks three role states: *defined* (intended), *detected* (actual), and *future* (planned), enabling drift detection. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI model inference. |
| **ML** | Machine Learning — a subset of AI focused on training models that can learn

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:09 AM EST.*
