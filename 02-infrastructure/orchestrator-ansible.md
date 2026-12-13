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

- **`inventory.json`** — the canonical host map. Each entry binds a hostname to its IP address, SSH connection parameters, and any group memberships. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, so a single IP change propagates everywhere.
- **`profile_infra.yaml`** — the role and service definition file. It declares which roles are **defined** (intended), which are **detected** (currently running), and which are **future** (planned). Service assignments such as `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag` are mapped to specific nodes here.

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads the profile and inventory to produce a per-node status line. For each host, it compares:

- `roles.defined` vs. `roles.detected`
- `services.defined` vs. `services.detected`

If either comparison diverges, the node is flagged **`DRIFT`**. If both match, it is **`SYNCED`**. This status is surfaced in the system prompt context so the Raphael control plane always knows the current infrastructure posture.

### Key Services by Node

| Service | Host | Function |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane UI/API |
| `raphael-router` | `orin-nano` | Fast triage routing |
| `raphael-stt` / `tts` | `orin-nano` | Speech-to-text / TTS |
| `raphael-rag` | `orin-nano` | RAG pipeline + Qdrant |
| `llama-server` | `maynard-Z170N-Gaming-5` | Tier-1 fast GPU inference |
| `llama-server` | `agx-orin` | Tier-2 deep reasoning |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **human-in-the-loop** gate:

1. **Define** — Update `profile_infra.yaml` with desired role/service state.
2. **Plan** — Run the relevant playbook in check/dry-run mode to preview changes.
3. **Approve** — Explicitly trigger the playbook execution. No automatic halt or auto-remediation occurs.
4. **Verify** — Post-run, the 3-state drift check re-evaluates all nodes and reports `SYNCED` or `DRIFT`.

### Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables like `${INVENTORY.orin-nano.ip}`. This means:

- IP changes require updating only `inventory.json`.
- Playbooks remain portable across network reconfigurations.
- The `lab-runner` tools resolve these variables at prompt-build time for context injection.

### Stateless Controller Design

`ai-master` runs the Ansible controller and `raphael-web` but is deliberately kept free of heavy workloads (no GPU inference, no large data stores). This ensures the control plane remains responsive even during large-scale provisioning operations across the cluster.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling (`tools/__init__.py`) loads the registry, reads inventory and profile data, and builds the system prompt with current cluster state. This means the Ansible-defined infrastructure state is directly visible to Raphael's reasoning layer — closing the loop between declared intent and live detection.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote servers using declarative YAML playbooks over SSH. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* (intended) configuration does not match its *detected* (actual) running state. |
| **SYNCED** | A status flag confirming that defined and detected states match — no changes needed. |
| **3-State Model** | The architecture pattern where each node tracks three role states: *defined* (intended), *detected* (current), and *future* (planned). |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text (converting audio to words) and Text-to-Speech (converting words to audio), respectively. |
| **GPU Inference** | Running a trained AI model on a GPU to generate outputs (e.g., text completions) — the compute-heavy part of AI workloads. |
| **Control Plane** | The management layer of a cluster — the node(s) responsible for orchestration, monitoring, and decision-making rather than raw workload execution. |
| **Playbook** | An Ansible YAML file that defines a set of tasks to automate against target hosts. |
| **Inventory** | An Ansible concept — a map of target hosts, their addresses, and connection details, used by playbooks to know *where* to act. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:19 AM EST.*
