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

The provisioning system evaluates each node against three role dimensions:

| State | Meaning |
|:---|:---|
| **Defined** | Roles declared in `profile_infra.yaml` |
| **Detected** | Roles actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged `DRIFT`. If everything matches, the node reports `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes in the inventory, compares their role and service dictionaries, and emits a status line per host.

This drift detection is critical: it prevents silent configuration rot where a node's actual state diverges from what the IaC declares.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative definition of what each node *should* be doing. It assigns services like `raphael-router`, `raphael-stt`, `raphael-rag`, and `llama-server` to specific role slots. The `inventory.json` file handles the networking layer — resolving hostnames to IPs so playbooks never hardcode addresses.

### Service Assignments by Node

- **`ai-master`**: `raphael-web` (Raphael control plane), Ansible controller role
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`tts` (speech), `raphael-rag` + Qdrant (retrieval), OtterWiki, NFS exports
- **`maynard-Z170N-Gaming-5`**: `llama-server` (bare-metal GPU inference for fast code & ops tasks)
- **`agx-orin`**: `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change to infrastructure state requires explicit playbook approval and execution. This means:

1. **Declare intent** in `profile_infra.yaml` (what roles/services each node should have).
2. **Resolve addresses** via `inventory.json` (no hardcoded IPs).
3. **Run playbooks** from `~/homelab-iac` on `ai-master` to converge state.
4. **Verify drift** — the 3-state model flags any divergence between defined and detected roles.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for provisioning and configuring each node
- Role definitions that map to the slots in `profile_infra.yaml`
- Inventory files that drive host resolution

### Drift Detection in Practice

The `lab-runner` tooling provides programmatic drift assessment. For each node in the inventory, it:

1. Reads the `roles` and `services` dictionaries from the node's configuration.
2. Compares `defined` vs. `detected` for both roles and services.
3. Outputs a status line: `hostname [SYNCED]` or `hostname [DRIFT]` with the specific role/service mismatch details.

This feeds into the Raphael system prompt via `build_system_prompt()`, ensuring the AI assistant always has current infrastructure awareness.

### Wiring Summary

| Component | Location | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` (`~/homelab-iac`) | Orchestrates all provisioning |
| Inventory | `inventory.json` | Hostname → IP resolution |
| Role definitions | `profile_infra.yaml` | Declares desired state per node |
| Drift checker | `lab-runner` tooling | Compares defined vs. detected |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **NFS** | Network File System — protocol for sharing files over a network between machines |
| **RAG** | Retrieval-Augmented Generation — AI technique where the model fetches relevant documents before answering |
| **STT** | Speech-to-Text — converting spoken audio into written text |
| **TTS** | Text-to-Speech — converting written text into spoken audio |
| **ML** | Machine Learning — algorithms that learn patterns from data to make predictions |
| **GPU** | Graphics Processing Unit — specialized chip for parallel computation, used for AI inference |
| **IP** | Internet Protocol address — unique numerical label for each device on a network |
| **DRIFT** | Status flag meaning a node's actual state doesn't match its declared configuration |
| **SYNCED** | Status flag meaning a node's actual state matches its declared configuration |
| **3-State Model** | Architecture pattern tracking defined, detected, and future roles per node |
| **Playbook** | An Ansible file containing ordered tasks to automate server configuration |
| **Inventory** | Ansible's mapping of hostnames to connection details (IPs, credentials) |
| **Stateless** | A system that doesn't retain session data between operations — each run starts fresh |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:25 PM EST.*
