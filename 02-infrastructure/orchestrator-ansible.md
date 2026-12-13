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

Provisioning state is split across two authoritative files that Ansible reads at playbook execution time:

- **`inventory.json`** — the canonical host map. Each entry binds a hostname to its IP address and SSH connection parameters. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, so a single IP change propagates everywhere.
- **`profile_infra.yaml`** — the role and service definition file. It declares which roles are **defined** for each node, which services should be active, and what **future roles** are planned. This file is the authority for the 3-state drift detection logic.

### Drift Detection

The `lab-runner` tooling reads `profile_infra.yaml` and compares each node's `defined` vs. `detected` roles and services. The logic is straightforward:

```
drift = "DRIFT" if (defined_roles != detected_roles
                    or defined_services != detected_services)
else "SYNCED"
```

Each node is reported with its current state, defined roles, detected roles, and any future roles queued for assignment. This gives the operator an instant snapshot of cluster health without manual inspection.

### Raphael Control Plane Integration

The `ai-master` node runs `raphael-web`, the Raphael control plane, which itself consumes the cluster state. The `build_system_prompt` function in `lab-runner/tools/__init__.py` assembles context from the tool registry and the 3-state architecture summary, feeding live infrastructure awareness into Raphael's reasoning loop. This means the AI assistant always knows which nodes are `SYNCED` or `DRIFT` without a separate query.

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **manual approval gate**:

1. **Edit** — Update `inventory.json` or `profile_infra.yaml` to reflect desired state.
2. **Review** — Inspect the diff; confirm role assignments and service mappings.
3. **Execute** — Run the relevant Ansible playbook explicitly. No playbook runs automatically.
4. **Verify** — Drift detection re-evaluates all nodes; confirm `SYNCED` status.

This design ensures **no automatic halt** — the system never blocks itself. If a playbook fails mid-run, the cluster remains in its last known good state until the operator intervenes.

### Address Resolution

All playbooks use variable-based addressing. For example, the control plane node is referenced as `${INVENTORY.ai-master.ip}`, not a hardcoded IP. This pattern applies to every node:

| Hostname | Address Variable | Role Slot |
|:---|:---|:---|
| `ai-master` | `${INVENTORY.ai-master.ip}` | Control Plane |
| `orin-nano` | `${INVENTORY.orin-nano.ip}` | Sensory & RAG Hub |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | Tier-1 Fast Tactician |
| `agx-orin` | `${INVENTORY.agx-orin.ip}` | Tier-2 Deep Strategist |

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`/`tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Future Role Planning

The `profile_infra.yaml` file supports a `future_roles` field per node. This allows the operator to plan upcoming role assignments before committing them to `defined_roles`. The drift detection reports these alongside current state, giving visibility into planned changes without affecting live configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages infrastructure using declarative YAML playbooks. It operates over SSH without requiring agents on target nodes. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's *defined* roles/services (what should be running) do not match its *detected* roles/services (what is actually running). Signals a configuration mismatch. |
| **SYNCED** | A state flag indicating that a node's defined and detected roles/services match. The node is in its expected configuration. |
| **3-State Model** | The Cluster 3-State Architecture: each node is tracked across three dimensions — *defined roles* (desired), *detected roles* (actual), and *future roles* (planned). |
| **NFS** | Network File System — a protocol allowing a node to mount and access file systems over the network, used here by `orin-nano` to serve shared storage. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services for converting spoken audio to text and text to spoken audio, respectively. Hosted on `orin-nano`. |
| **GPU Inference** | Running a machine learning model (such as an LLM) on a GPU for fast computation. `maynard-Z170N-Gaming-5` handles this for latency-sensitive tasks. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. Stored in `~/homelab-iac` and executed manually. |
| **Control Plane** | The node responsible for orchestration and management — here, `ai-master`, which runs the Ansible controller and Raphael web interface. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:39 AM EST.*
