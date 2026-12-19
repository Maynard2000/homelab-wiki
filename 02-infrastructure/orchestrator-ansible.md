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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role changes.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged as **`DRIFT`**. When all states align, the node is marked **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured summary like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This drift detection feeds directly into Raphael's situational awareness — the control plane can identify misconfigured or out-of-sync nodes without manual inspection.

### Service Assignments

Services are declared in `profile_infra.yaml` and bound to role slots. Key services include:

- **`raphael-web`** — the Raphael control plane UI and API, running on `ai-master`.
- **`raphael-router`** — fast triage and request routing, running on `orin-nano`.
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech pipelines on `orin-nano`.
- **`raphael-rag`** — retrieval-augmented generation with Qdrant vector store, on `orin-nano`.
- **`llama-server`** — bare-metal LLM inference, deployed on both `maynard-Z170N-Gaming-5` (Tier-1 fast) and `agx-orin` (Tier-2 deep).

### Infrastructure Profiles

The `profile_infra.yaml` file uses a structured schema where each node entry contains `roles` and `services` dictionaries. The `lab-runner` iterates over these entries, skipping any non-dict configurations, and extracts role and service data for drift evaluation. This design allows new nodes to be added to the inventory without modifying playbook logic — just update the profile and inventory files.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **manual approval gate**: no playbook runs automatically. An operator must explicitly invoke the relevant playbook, review the planned changes, and confirm execution. This prevents unintended configuration drift from automated triggers.

### Playbook Workflow

1. **Update `inventory.json`** if node addresses or connection parameters change.
2. **Update `profile_infra.yaml`** to reflect desired role and service assignments.
3. **Run the Ansible playbook** from `ai-master` to apply changes to target nodes.
4. **Verify sync status** — the 3-state drift detection confirms whether nodes reach `SYNCED` state post-deployment.

### Address Resolution

Nodes are never referenced by hardcoded IP. Instead, playbooks use inventory variable syntax:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

This ensures that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all playbooks and profiles resolve the new address automatically.

### Stateless Controller Design

`ai-master` functions purely as the Ansible control node and Raphael web host. It does not run inference workloads, store vector data, or handle media processing. This separation means:

- Control plane updates (Raphael web, Ansible) are isolated from workload changes.
- Heavy GPU workloads on `maynard` and `agx-orin` don't compete with orchestration tasks.
- The controller can be rebuilt or reconfigured without affecting running services on other nodes.

### Drift Monitoring Integration

The drift detection output from `lab-runner` is integrated into Raphael's system prompt via `build_system_prompt()`. This means the AI control plane has real-time visibility into cluster state — it knows which nodes are `SYNCED` and which are `DRIFT`, enabling it to flag issues or suggest remediation playbooks during conversations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **DRIFT** | A state flag indicating that a node's defined configuration does not match its detected (actual) configuration. |
| **SYNCED** | A state flag indicating that a node's defined and detected configurations are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, especially LLM inference. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings in RAG pipelines. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:26 PM EST.*
