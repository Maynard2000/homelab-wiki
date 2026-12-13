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

- **`inventory.json`** — the canonical host-to-IP mapping. Each entry provides the hostname, IP address, and SSH connection parameters. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, so a single IP change propagates everywhere.
- **`profile_infra.yaml`** — the role and service definition file. It declares which roles are **defined** (intended), which are **detected** (currently running), and which are **future** (planned). Service assignments like `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag` are bound to specific role slots here.

### Drift Detection

The `lab-runner` tooling reads both files and compares defined vs. detected roles and services for each node. The comparison logic is straightforward:

- If `roles.defined ≠ roles.detected` **or** `services.defined ≠ services.detected` → flag as **`DRIFT`**.
- If both match → flag as **`SYNCED`**.

This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

Drift detection is read-only — it never triggers automatic remediation. An operator must review the drift and explicitly run the appropriate Ansible playbook to reconcile.

### Raphael Service Bindings by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Playbook Execution Model

All provisioning changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **manual approval gate**:

1. **Detect** — Run drift detection to compare current cluster state against `profile_infra.yaml`.
2. **Review** — Operator inspects `DRIFT` flags and decides whether to proceed.
3. **Execute** — Operator explicitly invokes the relevant Ansible playbook. No playbook runs automatically.

This design ensures that no node configuration changes without human intent, preventing accidental outages or unintended role reassignments.

### SSH & Connectivity

Ansible connects to target nodes using SSH credentials and addresses resolved from `inventory.json`. Each node entry in the inventory supplies the connection details needed for Ansible to reach the host. Because addresses are variable-referenced, updating `inventory.json` after a network change (e.g., DHCP lease renewal or static IP reassignment) is the only step needed before the next playbook run.

### Repository Layout

The `homelab-iac` repository on `ai-master` contains:

- **`inventory.json`** — host/IP/connection mappings.
- **`profile_infra.yaml`** — role slots, service bindings, infrastructure profiles.
- **Playbooks** — Ansible playbooks for provisioning and configuration management.
- **`ARCHITECTURE.md`** — documents the cluster topology and role-slot design.

The `lab-runner` tooling (Python-based) sits alongside the playbooks and provides the drift-detection and system-prompt-building utilities that feed Raphael's awareness of cluster state.

### No Automatic Halt Policy

A critical design principle: the provisioning system **never halts automatically**. If a node goes offline or a service fails to start, the system does not freeze or block other operations. Instead, drift is flagged and surfaced for operator review. This keeps the homelab resilient — a single node failure does not cascade into a provisioning lockout.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks over SSH. |
| **IaC** | Infrastructure as Code — managing server and network configuration through version-controlled files rather than manual setup. |
| **DRIFT** | A status flag meaning the *intended* configuration (defined) does not match the *actual* running state (detected) on a node. |
| **SYNCED** | A status flag meaning the intended and actual configurations match — no action needed. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **NFS** | Network File System — a protocol allowing one machine to share files over the network so other machines can read/write them as if local. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, widely used for AI inference workloads. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution, used by Ansible to manage nodes. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for Ansible playbooks and configuration files. |
| **3-State Model** | The pattern of tracking each node's roles in three states: *defined* (intended), *detected* (actual), and *future* (planned). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:05 AM EST.*
