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

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains the Ansible playbooks, roles, and inventory files that govern all provisioning. Key components include:

- **`inventory.json`** — The dynamic host registry. Each entry maps a hostname to its IP address, SSH connection details, and assigned roles. This file is the authoritative source for node addressing across the cluster.
- **`profile_infra.yaml`** — The infrastructure profile definition. This file declares role slots, service assignments, and hardware profiles for each node. It is the source for the **defined** state in the 3-State model.
- **Playbooks & Roles** — Ansible playbooks reference variables from both files above, eliminating hardcoded values. Roles encapsulate service installation, configuration templating, and systemd unit management.

### Cluster 3-State Drift Detection

The drift detection logic evaluates each node across three dimensions:

| State | Description |
|:---|:---|
| **Defined** | Roles and services declared in `profile_infra.yaml` |
| **Detected** | Roles and services actually running on the node |
| **Future** | Planned or upcoming role assignments |

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When they match, the node is `SYNCED`. This evaluation is performed programmatically by the `lab-runner` tooling, which iterates over all nodes in the inventory and produces a status report:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism ensures the homelab owner always has visibility into configuration divergence without manual inspection.

### Raphael Control Plane Integration

The `ai-master` node hosts `raphael-web`, the Raphael control plane, which consumes the infrastructure state data. The `lab-runner` tools build system prompts that include the Cluster 3-State architecture summary, giving Raphael awareness of the current cluster topology and drift status. This integration means the AI assistant can reason about infrastructure state contextually.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook execution on `ai-master`. The workflow is:

1. **Edit** `inventory.json` or `profile_infra.yaml` to declare desired state changes.
2. **Run** the relevant Ansible playbook from `~/homelab-iac` on `ai-master`.
3. **Verify** drift status — the 3-State model reports `SYNCED` or `DRIFT` per node.

No automatic halt or rollback occurs. Changes are applied only when the operator explicitly approves and executes the playbook. This design prevents accidental service disruption while maintaining full operational control.

### Variable Resolution

All host addresses use the `${INVENTORY.<hostname>.ip}` variable pattern, resolved at playbook runtime from `inventory.json`. This means:

- IP changes require only an update to `inventory.json`.
- Playbooks and roles never contain hardcoded addresses.
- Role assignments in `profile_infra.yaml` drive which services Ansible deploys to which nodes.

### Service Deployment Targets

| Hostname | Key Deployed Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

Each service is managed through its corresponding Ansible role, with systemd units configured to ensure persistence across reboots.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using declarative YAML playbooks. It connects to nodes over SSH and applies configuration without requiring agents on target machines. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable definition files rather than manual processes. |
| **3-State Model** | The homelab's drift-detection framework that compares a node's **defined** state (what should be running), **detected** state (what is actually running), and **future** state (what is planned) to identify configuration divergence. |
| **DRIFT** | A status flag indicating that a node's defined roles/services do not match what is actually detected on the node — meaning configuration has diverged from the declared intent. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — the node is running exactly what the infrastructure profile declares. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model's responses are grounded in retrieved documents from a vector database, reducing hallucination. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. Used in the homelab for shared storage from `orin-nano`. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — services that convert spoken audio to written text and vice versa, hosted on `orin-nano`. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings, central to the homelab's RAG pipeline. |
| **GPU Inference** | Running a machine learning model (like an LLM) on a graphics processing unit for faster computation compared to CPU-only execution. |
| **Systemd** | The init system and service manager on Linux. It manages how services start, stop, and restart, ensuring they persist across reboots. |
| **Playbook** | An Ansible file (written in YAML) that defines a set of tasks to execute on target nodes — such as installing software, copying config files, or starting services. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:08 PM EST.*
