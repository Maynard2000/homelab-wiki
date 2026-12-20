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

The provisioning system evaluates each node against three state dimensions:

| State Field | Meaning |
|:---|:---|
| `defined` | Roles/services declared in `profile_infra.yaml` |
| `detected` | Roles/services actually running on the node |
| `future` | Planned roles not yet assigned |

When `defined` diverges from `detected` for either roles or services, the node is flagged **`DRIFT`**. When they match, the node is **`SYNCED`**. This check is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory and compares their role and service dictionaries:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — Tier-1 for fast code/ops tasks, Tier-2 for high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the provisioning pipeline never stops itself mid-execution. If a change is needed, it must be committed to `homelab-iac` and approved via playbook invocation.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than raw IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the control plane address
- `${INVENTORY.orin-nano.ip}` resolves to the sensory/RAG hub
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` resolves to Tier-1 GPU
- `${INVENTORY.agx-orin.ip}` resolves to Tier-2 GPU

This means if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks, roles, and service definitions pick up the change automatically.

### Drift Detection in Practice

The drift detection runs as part of the `lab-runner` system prompt builder. It reads the node registry, compares defined vs. detected states, and outputs a structured status report. This report feeds into Raphael's context so the AI assistant always knows the current cluster topology and can flag discrepancies before they cause issues.

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for provisioning each role slot
- Role definitions matching the `profile_infra.yaml` slots
- Inventory files (`inventory.json`) for dynamic resolution
- Architecture documentation (`ARCHITECTURE.md`)

Changes to infrastructure state are made by editing these files and running the appropriate playbook — never by manual SSH configuration on target nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's declared configuration (`defined`) does not match what's actually running (`detected`). |
| **SYNCED** | A status flag indicating that a node's declared and detected states are in agreement. |
| **NFS** | Network File System — a protocol for accessing files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting audio to text and text to audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **3-State Model** | The architecture pattern of tracking each node's `defined`, `detected`, and `future` roles to manage infrastructure lifecycle. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target hosts. |
| **Inventory** | The Ansible configuration file listing all managed hosts and their connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:05 AM EST.*
