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

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

| Component | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-based provisioning and configuration tasks |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares the node should be running.
2. **Detected Roles** — what is actually observed on the node at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

When `defined` and `detected` roles or services diverge, the node is flagged as `DRIFT`. When they match, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory, compares role and service dictionaries, and produces a status line per host:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds into the Raphael control plane's system prompt, giving the AI assistant real-time awareness of infrastructure state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `profile_infra.yaml` file is the authoritative source for these assignments. Any change to a node's expected service set must be made here first, then propagated via playbook execution.

---

## Deployment & Wiring

### Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning the infrastructure will never stop or degrade due to an automated safety trigger. Instead, any corrective action requires a human to review and approve the relevant playbook before execution.

### Workflow

1. **Edit `profile_infra.yaml`** to reflect desired role or service changes.
2. **Update `inventory.json`** if host addresses or connection parameters have changed.
3. **Run the appropriate Ansible playbook** from `~/homelab-iac` on `ai-master`.
4. **Verify drift status** — the 3-state model will report `SYNCED` or `DRIFT` for each node post-run.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current address.
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current address.

This pattern applies to all four nodes. If a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all playbooks and role references remain valid.

### Integration with Raphael Control Plane

The drift detection output is consumed by the `lab-runner` Python tooling, which builds a system prompt incorporating the current cluster state. This allows the Raphael AI assistant to reason about infrastructure health and suggest corrective actions, but never to execute them autonomously.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and provisioning systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's defined (expected) state differs from its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no action needed. |
| **Cluster 3-State Model** | The provisioning pattern evaluating each node across defined roles, detected roles, and future roles to track infrastructure alignment. |
| **Playbook** | An Ansible file containing ordered tasks and roles to execute on target nodes. |
| **Inventory** | The Ansible configuration (`inventory.json`) that maps hostnames to connection details and IP addresses. |
| **Profile** | The infrastructure profile (`profile_infra.yaml`) declaring what roles and services each node should run. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:44 AM EST.*
