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

The provisioning system evaluates every node against three state dimensions:

| State Dimension | Description |
|:---|:---|
| **Defined Roles** | What the node *should* be running per `profile_infra.yaml` |
| **Detected Roles** | What the node is *actually* running at inspection time |
| **Future Roles** | Planned or staged roles not yet activated |

Drift is computed by comparing defined vs. detected roles and services. If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This logic is implemented in the `lab-runner` tooling (`tools/__init__.py`), which iterates over all nodes in the inventory and emits a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This status feeds into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative source for role slot definitions. Each node entry contains a `roles` dictionary (with `defined`, `detected`, and `future` keys) and a `services` dictionary. The Ansible playbooks reference these profiles rather than embedding role assignments inline, keeping the separation of concerns clean.

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **Qdrant** — vector database for RAG
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but serve different tiers: fast tactical inference vs. high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the infrastructure never enters an undefined or paused state due to an automated process. Any change to node roles, services, or configuration requires a deliberate playbook invocation.

### Playbook Repository

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot's configuration
- Role definitions that map to `profile_infra.yaml` entries
- Inventory integration via `inventory.json`

### Drift Monitoring Integration

The `lab-runner` tooling reads the inventory and profile data to produce drift reports. These reports are consumed by the Raphael control plane's prompt builder, which assembles a system prompt including the current cluster state. This means any Ansible-driven change is immediately reflected in the AI assistant's situational awareness on the next prompt build cycle.

### Wiring Summary

| Component | Location | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` (`~/homelab-iac`) | Orchestrates all provisioning |
| Inventory source | `inventory.json` | Resolves hostnames to IPs |
| Role definitions | `profile_infra.yaml` | Defines role slots & services |
| Drift detection | `lab-runner/tools/__init__.py` | Compares defined vs. detected |
| Status consumer | `build_system_prompt()` | Feeds state to Raphael AI |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's actual configuration has diverged from its intended (defined) configuration. |
| **SYNCED** | A status flag indicating that a node's actual configuration matches its intended configuration. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* roles, and *future* roles to identify configuration drift. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | A server application that runs large language models locally for inference. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials, groups). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:23 PM EST.*
