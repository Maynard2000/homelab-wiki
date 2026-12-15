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

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing its **defined** state (what Ansible declares it should be) against its **detected** state (what is actually running). When these diverge — either in roles or services — the node is flagged `DRIFT`. When they match, it's `SYNCED`. This is computed programmatically:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This feeds directly into the Raphael system prompt, giving the AI real-time awareness of infrastructure health.

---

## Configuration & Components

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Role Slot Details

Each node occupies a defined **role slot** in `profile_infra.yaml`. The role slot determines which services and workloads are assigned:

- **Control Plane (`ai-master`)** — Runs `raphael-web` (the Raphael control plane) and serves as the Ansible controller. It is stateless by design, meaning it does not carry persistent workload state. All heavy computation is delegated to other nodes.

- **Sensory & RAG Hub (`orin-nano`)** — The most service-dense node. Hosts the fast triage router (`raphael-router`), speech-to-text and text-to-speech services (`raphael-stt` / `raphael-tts`), the Qdrant vector database with `raphael-rag`, OtterWiki, and NFS exports. This node handles the sensory I/O pipeline.

- **Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5`)** — A bare-metal x86 node with GPU acceleration. Runs `llama-server` for fast code generation and operational tasks where latency matters most.

- **Tier-2 Deep Strategist (`agx-orin`)** — An NVIDIA Jetson AGX Orin node handling high-context deep reasoning via `llama-server`, a Qdrant/RAG mirror for redundancy, and vision/ML offload tasks.

### Service Registry

The `lab-runner` maintains a **tool registry** (`REGISTRY`) that maps each available tool/service to its metadata and description. This registry is loaded at startup via `reload_registry()` and used to build the system prompt dynamically. Only explicitly requested tools (via `only_tools`) are included in a given prompt build, keeping context windows lean.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. If a configuration change is needed, it requires explicit playbook approval and execution by the operator. This prevents runaway automation from destabilizing the cluster.

### Dynamic Address Resolution

Playbooks never hardcode IP addresses. Instead, they reference inventory variables:

| Variable Pattern | Resolves To |
|:---|:---|
| `${INVENTORY.ai-master.ip}` | Control plane IP |
| `${INVENTORY.orin-nano.ip}` | Sensory hub IP |
| `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | Tier-1 GPU node IP |
| `${INVENTORY.agx-orin.ip}` | Tier-2 strategist IP |

These variables are sourced from `inventory.json` at playbook runtime, meaning a single inventory update propagates across all playbooks without modification.

### Drift Monitoring Integration

The drift detection logic in `lab-runner/tools/__init__.py` reads node configurations from the inventory, compares defined vs. detected roles and services, and outputs a structured status report. This report is injected into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant full visibility into cluster state during conversations.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot's provisioning
- The `ARCHITECTURE.md` canonical reference
- Integration with `profile_infra.yaml` for role definitions

Deployment is manual-trigger only — there are no cron jobs, no auto-remediation, and no automatic halts. The operator reviews drift reports, decides on corrective action, and runs the appropriate playbook.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. No agent software needed on target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. Used here for shared storage. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **Qdrant** | An open-source vector database optimized for storing and searching embeddings (numerical representations of text/images used in RAG). |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, used here for AI inference acceleration. |
| **ML** | Machine Learning — the field of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* configuration (what it actually is). Signals misconfiguration. |
| **SYNCED** | A status flag indicating a node's defined and detected configurations match — the node is in its expected state. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions:

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:18 PM EST.*
