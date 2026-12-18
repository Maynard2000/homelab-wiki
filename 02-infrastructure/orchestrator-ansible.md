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
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-specific Ansible playbooks for each node |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the infrastructure profile declares the node should run.
- **Detected roles** — what is actually observed running on the node.
- **Future roles** — planned or upcoming role assignments.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When they match, it's `SYNCED`. This produces a status line per node:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI awareness of infrastructure state before executing any actions.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`/`tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context reasoning), Qdrant/RAG mirror, vision/ML |

### Stateless Controller Design

The `ai-master` node is deliberately kept lightweight. It does not run inference workloads or heavy storage services. Its role is purely orchestration — running Ansible playbooks, hosting the Raphael web interface, and maintaining the canonical infrastructure definitions. This separation ensures that control plane operations are never starved by workload demands on other nodes.

---

## Deployment & Wiring

### Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` with desired role/service state.
2. **Inventory** — `inventory.json` resolves hostnames to live IPs and connection parameters.
3. **Execute** — Run the appropriate playbook targeting specific nodes by hostname variable.
4. **Verify** — Drift detection compares defined vs. detected state post-execution.

### No Automatic Halt Policy

A critical design principle: the system **never automatically halts**. If a configuration change is needed, it requires explicit Ansible playbook approval and execution. This prevents accidental service disruptions from automated remediation logic.

### Variable Resolution

All node references in playbooks use inventory variables rather than hardcoded values:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current IP
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current IP
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` resolves to that node's IP
- `${INVENTORY.agx-orin.ip}` resolves to `agx-orin`'s IP

This means physical network changes (new IPs, DHCP renewals) only require an `inventory.json` update — no playbook modifications needed.

### Integration with Raphael Tooling

The `lab-runner` Python tooling reads the same `profile_infra.yaml` and `inventory.json` files to build context for Raphael's system prompt. This creates a unified view where:

- Infrastructure state is defined once in YAML/JSON
- Both Ansible and Raphael consume the same source of truth
- Drift detection informs AI-driven operational decisions

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's defined configuration does not match what is actually detected running on it. |
| **SYNCED** | A state flag indicating that a node's defined configuration matches its detected state — no divergence. |
| **NFS** | Network File System — a protocol allowing remote systems to access shared file storage over a network. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where retrieved documents augment the model's context for better answers. |
| **STT/TTS** | Speech-to-Text / Text-to-Speech — services that convert between spoken audio and written text. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — the field of AI focused on training models that learn patterns from data. |
| **Cluster 3-State Model** | The architecture pattern where each node has three evaluated states: defined (desired), detected (actual), and future (planned). |
| **Stateless Controller** | A design principle where the orchestration node holds no persistent workload state, making it easy to replace or restart. |
| **Playbook** | An Ansible file containing ordered tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible concept (here `inventory.json`) that maps logical hostnames to physical connection details. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:53 AM EST.*
