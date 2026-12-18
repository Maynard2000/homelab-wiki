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

1. **Defined Roles** — what the infrastructure profile declares a node *should* be running.
2. **Detected Roles** — what is *actually* detected on the node at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. If either `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory and produces a status report per host.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `profile_infra.yaml` file is the authoritative source for these assignments. Role slots are defined there and referenced by playbooks, keeping configuration declarative and auditable.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` as the Ansible control node. The workflow follows a strict approval gate:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Review** changes — no automatic execution or halt occurs.
3. **Execute** via explicit Ansible playbook invocation against target hosts.

This means the system never self-modifies. Every infrastructure change is a deliberate, human-approved action.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IPs. The pattern used throughout:

```
${INVENTORY.<hostname>.ip}
```

This resolves at runtime from `inventory.json`, making the entire provisioning layer resilient to IP changes, DHCP reassignments, or network reconfiguration without playbook modifications.

### Drift Reporting Integration

The `lab-runner` tooling integrates with the Ansible inventory to produce cluster status reports. For each node, it outputs:

- Hostname and sync status (`DRIFT` / `SYNCED`)
- Defined roles vs. detected roles
- Future role assignments

This feeds into the Raphael control plane for monitoring and alerting, giving the operator a real-time view of infrastructure health without manual inspection.

### Playbook Approval Gate

A critical design principle: **no automatic halt or automatic execution**. The system is designed to flag drift and report it, but never to take corrective action without explicit operator approval via an Ansible playbook run. This prevents runaway automation from destabilizing the cluster.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning, configuration management, and application deployment. Uses YAML-based playbooks and JSON/YAML inventories. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference workloads. |
| **Drift** | A state mismatch between what infrastructure is *defined* to be (desired state) and what it *actually* is (detected state). |
| **SYNCED** | Status indicating defined state matches detected state — no drift present. |
| **Control Plane** | The node responsible for orchestration, configuration management, and coordination — here, `ai-master`. |
| **Inventory** | The Ansible concept of a structured list of target hosts and their connection parameters, stored here as `inventory.json`. |
| **Profile** | A declarative definition of a node's intended role, services, and configuration, stored in `profile_infra.yaml`. |
| **Playbook** | An Ansible file containing ordered tasks to execute on target hosts, forming the unit of automated infrastructure change. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:23 AM EST.*
