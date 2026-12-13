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

## Configuration & Components

### Inventory & Profile Files

Provisioning state is split across two authoritative files that Ansible reads at playbook execution time:

- **`inventory.json`** provides the network topology — hostname-to-IP mappings, SSH connection parameters, and any host-level variables needed for targeting.
- **`profile_infra.yaml`** declares the desired role assignments and service bindings for each node. This is the "defined" state in the 3-State model.

Together they eliminate the need for hardcoded addresses in playbooks. Variables like `${INVENTORY.ai-master.ip}` resolve at runtime, making the entire IaC setup portable and resilient to IP changes.

### Drift Detection

The `lab-runner` tooling reads node configuration and compares `defined` vs. `detected` roles and services. Each node is tagged:

- **`SYNCED`** — defined and detected states match; no action needed.
- **`DRIFT`** — a mismatch exists; manual review and playbook approval are required.

This comparison is performed programmatically by iterating over the `nodes` dictionary, checking `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. The output is a structured status line per host, feeding into the Raphael control plane's situational awareness.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **no automatic halt** policy — the system never self-terminates or blocks on its own. Instead, any configuration change requires explicit playbook approval before it runs. This prevents accidental disruption while keeping the homelab operational.

### Wiring the Control Plane

The Ansible controller on `ai-master` connects to all target nodes via SSH using credentials and addresses resolved from `inventory.json`. The `profile_infra.yaml` file maps each node to its role slot, ensuring playbooks target the correct hosts for their assigned responsibilities.

### Integration with Raphael

The `lab-runner` tooling integrates with the Ansible state by reading node configurations and building system prompts that include the Cluster 3-State architecture summary. This allows Raphael to understand the current infrastructure state and reason about provisioning decisions without directly executing changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A state flag indicating that a node's defined (desired) configuration does not match its detected (actual) configuration. |
| **SYNCED** | A state flag indicating that a node's defined and detected configurations match — no action needed. |
| **3-State Model** | The Cluster architecture pattern where each node tracks three states: defined roles (desired), detected roles (actual), and future roles (planned). |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in the RAG pipeline. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **SSH** | Secure Shell — a protocol for securely accessing and managing remote machines over a network. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:24 AM EST.*
