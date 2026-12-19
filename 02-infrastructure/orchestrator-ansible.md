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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring that IP changes propagate automatically without manual playbook edits.

---

## Configuration & Components

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift status is computed programmatically. The `lab-runner` tooling iterates over all nodes, comparing defined vs. detected roles and services:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

### Stateless Controller Principle

The `ai-master` node is deliberately kept lightweight. It does not run inference workloads or heavy storage services. This ensures the Ansible controller remains responsive and the control plane is never starved of resources by the very workloads it manages.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy:

- Changes are never applied silently.
- Every playbook run requires explicit approval before execution.
- The system will not pause or stop itself — it relies on human-in-the-loop gating.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IPs:

```yaml
# Example variable reference
host: ${INVENTORY.orin-nano.ip}
```

This means:
- IP changes only require an update to `inventory.json`.
- All playbooks, roles, and tasks automatically pick up the new address.
- No stale references accumulate in the repository.

### Drift Detection Workflow

1. **Inventory scan** — Ansible gathers facts from all nodes.
2. **Role comparison** — Detected roles are compared against `profile_infra.yaml` definitions.
3. **Status output** — Each node is tagged `SYNCED` or `DRIFT`.
4. **Prompt injection** — Drift status feeds into the Raphael system prompt via `lab-runner` tooling, making the AI aware of infrastructure state.

### Integration with Raphael Control Plane

The `lab-runner` Python package provides the bridge between Ansible-managed infrastructure state and the Raphael AI assistant:

- `reload_registry()` loads available tools and their metadata.
- `build_system_prompt()` constructs the AI's context, including live cluster 3-state architecture data.
- Node status lines are injected directly into the prompt, giving Raphael real-time visibility into which nodes are drifted.

This tight integration means the AI can reason about infrastructure state — for example, suggesting remediation when a `DRIFT` condition is detected on a node.

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Ansible playbooks for provisioning and configuration management.
- `inventory.json` for dynamic host resolution.
- `profile_infra.yaml` for role and service definitions.
- `ARCHITECTURE.md` as canonical documentation.

All infrastructure-as-code lives here. No other node maintains its own provisioning state — they are all managed from this single control point.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages systems using declarative YAML playbooks. It acts as the "hands" that provision and maintain homelab nodes. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure (servers, networks, services) through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model retrieves relevant documents from a knowledge base before generating a response, improving accuracy and grounding. |
| **NFS** | Network File System — a protocol that allows a node to access files over the network as if they were local storage. Used here for shared storage across cluster nodes. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. Hosted on `orin-nano`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for running AI inference workloads on `maynard` and `agx-orin`. |
| **ML** | Machine Learning — a subset of AI focused on training models that can make predictions or decisions from data. |
| **Qdrant** | An open-source vector database used to store and search embeddings (numerical representations of text/images) for the RAG pipeline. |
| **Drift** | A state mismatch between what a node *should* be configured as

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:23 AM EST.*
