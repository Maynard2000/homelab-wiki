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

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three role dimensions:

| State | Meaning |
|:---|:---|
| **Defined** | Roles declared in `profile_infra.yaml` |
| **Detected** | Roles actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when `defined` services don't match `detected` services — the node is flagged **`DRIFT`**. If all states align, the node reports **`SYNCED`**. This check is implemented in the `lab-runner` tooling, which iterates over all nodes, compares role and service dictionaries, and emits a status line per host.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: it runs the fast triage router (`raphael-router`), speech-to-text and text-to-speech services (`raphael-stt` / `raphael-tts`), the Qdrant vector database with `raphael-rag`, OtterWiki, and NFS exports. Both GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) run `llama-server` instances but at different tiers — `maynard` handles fast code and ops tasks, while `agx-orin` handles high-context deep reasoning and serves as a Qdrant/RAG mirror with vision/ML offload capabilities.

### Stateless Controller Design

The `ai-master` node is deliberately kept lightweight. It runs only `raphael-web` (the Raphael control plane) and hosts the `homelab-iac` repository. No heavy inference or storage workloads are assigned to it. This separation ensures the Ansible controller remains responsive and that infrastructure changes are never bottlenecked by workload contention.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **manual approval gate**: no playbook runs automatically. Every change requires explicit invocation, preventing unintended state mutations across the cluster.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current address
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current address
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` resolves to `maynard`'s current address
- `${INVENTORY.agx-orin.ip}` resolves to `agx-orin`'s current address

This pattern eliminates stale IP references. When a node's address changes, updating `inventory.json` is sufficient — all playbooks pick up the new value automatically.

### Drift Detection in Practice

The `lab-runner` Python tooling reads node configurations and performs drift analysis. For each host, it compares:

1. `roles.defined` vs. `roles.detected`
2. `services.defined` vs. `services.detected`

If either comparison fails, the node is marked `DRIFT`. This feeds into the Raphael control plane's situational awareness, allowing the system to surface infrastructure inconsistencies without manual inspection.

### Provisioning Workflow

1. **Define** desired state in `profile_infra.yaml` (roles, services, profiles).
2. **Map** hostnames to addresses in `inventory.json`.
3. **Invoke** the relevant Ansible playbook from `~/homelab-iac` on `ai-master`.
4. **Verify** drift status — nodes should report `SYNCED` after successful provisioning.
5. **Plan** future roles by adding entries to the `future` role set in node configs.

### Safety Guarantees

- **No automatic halt**: The system never stops itself. Changes only occur through explicit playbook execution.
- **No hardcoded IPs**: All addresses resolve from inventory variables.
- **Single source of truth**: `homelab-iac` is the canonical repository; no ad-hoc configuration exists outside it.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using declarative playbooks written in YAML. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local storage. |
| **STT** | Speech-to-Text — the process of converting spoken audio into written text. |
| **TTS** | Text-to-Speech — the process of converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's declared configuration (defined state) does not match what is actually running (detected state). |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state — no discrepancies. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what roles are *defined* (intended), what roles are *detected* (actual), and what roles are *future* (planned). |
| **Playbook** | An Ansible

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:58 PM EST.*
