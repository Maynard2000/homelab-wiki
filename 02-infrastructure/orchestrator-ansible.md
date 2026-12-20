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

Drift is computed by comparing defined vs. detected roles and services. If either `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When both match, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory and produces a status line per host:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This status feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster health.

### Dynamic Address Resolution

All playbooks and tooling reference nodes by hostname variable rather than literal IP. The pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This means:

- IP changes require only an update to `inventory.json`.
- No playbook edits are needed when network topology shifts.
- Stale references are structurally impossible.

### Stateless Control Plane Design

`ai-master` runs `raphael-web` (the Raphael control plane) and hosts the Ansible repository, but is not a workload target. This separation ensures that provisioning operations never compete with inference or routing workloads for resources.

---

## Deployment & Wiring

### Execution Model

All infrastructure changes flow through explicit Ansible playbook execution. The system enforces a **no-automatic-halt** policy — meaning the provisioning pipeline will never pause or stop itself unexpectedly. Any change to cluster state requires deliberate playbook approval and invocation.

### Drift Monitoring Integration

The drift detection logic in `lab-runner/tools/__init__.py` runs as part of the Raphael tooling layer. It reads the node registry (populated from `inventory.json` and `profile_infra.yaml`), computes per-node drift status, and injects the results into the system prompt. This gives Raphael contextual awareness of which nodes are out of sync without requiring manual status checks.

### Playbook Approval Flow

1. Changes are authored in `~/homelab-iac` on `ai-master`.
2. Playbooks are reviewed and approved explicitly.
3. Ansible executes against targets resolved from `inventory.json`.
4. Post-execution, drift detection confirms `SYNCED` state.

### Key Paths

| Path | Location |
|:---|:---|
| IaC Repository | `ai-master:~/homelab-iac` |
| Inventory File | `homelab-iac/inventory.json` |
| Infra Profile | `homelab-iac/profile_infra.yaml` |
| Drift Tooling | `lab-runner/tools/__init__.py` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning and configuration management. Uses YAML-based playbooks to define desired system state. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **Drift** | A state where a node's actual configuration (detected) differs from its intended configuration (defined). Indicates misconfiguration or unauthorized changes. |
| **SYNCED** | The state where a node's defined and detected roles/services match — no drift present. |
| **Control Plane** | The node responsible for orchestration, decision-making, and management — as opposed to worker nodes that execute workloads. |
| **Stateless** | A design principle where a component retains no persistent session or workload state, making it easily replaceable or restartable. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to execute against target hosts. |
| **Inventory** | The Ansible concept of a list of managed hosts and their connection parameters. |
| **Qdrant** | A vector database used for storing and searching embeddings — key to RAG pipelines. |
| **llama-server** | A server application that hosts large language models for inference, typically running on GPU hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:06 AM EST.*
