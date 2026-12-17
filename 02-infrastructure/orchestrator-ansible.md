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
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| Playbooks | Role-based provisioning and configuration |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node should be running.
2. **Detected Roles** — what is actually observed running on the node.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected states for both roles and services. If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This check is performed programmatically by the `lab-runner` tooling, which iterates over all nodes in the inventory and produces a status report:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This report feeds into the Raphael control plane's system prompt builder, giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

From `profile_infra.yaml`, the following services are assigned:

- **`ai-master`**: `raphael-web` (control plane UI/API)
- **`orin-nano`**: `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant vector store, OtterWiki, NFS exports
- **`maynard-Z170N-Gaming-5`**: `llama-server` (fast inference for code & ops tasks)
- **`agx-orin`**: `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload

### Stateless Controller Design

The `ai-master` node is deliberately kept lightweight. It does not run inference workloads or heavy storage services. Its role is purely orchestration: running Ansible playbooks, hosting the Raphael web interface, and maintaining the canonical infrastructure definitions. This separation ensures that provisioning operations never compete with production workloads for resources.

---

## Deployment & Wiring

### Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` with desired state changes.
2. **Review** — Changes are reviewed before execution; no automatic halt or auto-apply occurs.
3. **Execute** — Run the relevant Ansible playbook targeting affected nodes.
4. **Verify** — Drift detection confirms whether nodes have reached `SYNCED` state.

### Connection & Networking

Nodes are addressed by hostname variables resolved at runtime:

| Node | Address Variable |
|:---|:---|
| `ai-master` | `${INVENTORY.ai-master.ip}` |
| `orin-nano` | `${INVENTORY.orin-nano.ip}` |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| `agx-orin` | `${INVENTORY.agx-orin.ip}` |

No playbooks contain hardcoded IPs. All connections route through the inventory resolution layer, making the system resilient to network reconfiguration.

### Integration with Raphael Control Plane

The `lab-runner` tooling integrates with the Ansible inventory to build context for the Raphael AI assistant. The `build_system_prompt()` function assembles the Cluster 3-State architecture report, which is injected into the AI's system prompt. This creates a feedback loop: Ansible provisions infrastructure → drift detection reports state → Raphael understands cluster topology → Raphael can reason about infrastructure changes.

### Safety Guarantees

- **No automatic halt**: The system never stops itself. All changes require explicit playbook approval.
- **Dynamic resolution**: IP and role changes propagate through inventory files, not playbook edits.
- **Drift visibility**: Every provisioning cycle produces a clear `SYNCED`/`DRIFT` status per node, making configuration drift immediately visible.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning and configuring systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector store. |
| **NFS** | Network File System — a protocol allowing nodes to share file storage over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — specialized hardware used for parallel computation, especially ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's actual state differs from its defined/desired state. |
| **SYNCED** | A status flag indicating that a node's actual state matches its defined/desired state. |
| **Cluster 3-State** | The model of tracking each node across defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials, groups). |
| **Control Plane** | The orchestration layer that manages and coordinates other nodes without running heavy workloads itself. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:15 AM EST.*
