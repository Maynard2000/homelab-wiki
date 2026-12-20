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

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running, discovered at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic lives in `lab-runner/tools/__init__.py`, where each node's configuration is inspected:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

When drift is detected, the system surfaces it in the cluster status report — it does **not** automatically remediate or halt. This is a deliberate design choice: all corrective actions require explicit playbook approval.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection logic, system prompt builder |

### Raphael Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation with Qdrant vector store
- **OtterWiki** — wiki rendering service
- **NFS** — network file sharing for cluster-wide storage

Both GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) run `llama-server` but serve different inference tiers — fast tactical code/ops tasks versus high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. All playbooks reference inventory variables rather than hardcoded addresses, making the setup portable across network changes.

### Execution Model

- **No automatic halts.** The system never stops itself on drift detection. All changes flow through explicit Ansible playbook runs.
- **Manual approval gate.** Operators review drift reports and trigger remediation playbooks as needed.
- **Dynamic IP resolution.** Variables like `${INVENTORY.orin-nano.ip}` resolve at playbook runtime from `inventory.json`, eliminating stale-reference bugs.

### Drift Reporting Flow

1. `lab-runner` reads node configs from the registry.
2. For each node, it compares `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected`.
3. Output is a structured status line per node: `hostname [SYNCED|DRIFT]: defined_roles=..., detected_roles=..., future_roles=...`.
4. This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI awareness of cluster state.

### Playbook Repository Structure

The `homelab-iac` repo at `~/homelab-iac` on `ai-master` contains:

- Playbooks for provisioning and configuring each node role.
- `ARCHITECTURE.md` as the canonical reference document.
- Integration with `profile_infra.yaml` for role slot definitions.

The `lab-runner` tooling bridges the gap between raw infrastructure state and the Raphael AI layer, ensuring the control plane always has an accurate, real-time view of cluster topology and drift status.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing machines to share files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, widely used for AI inference. |
| **ML** | Machine Learning — a branch of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's *actual* configuration differs from its *intended* configuration. |
| **SYNCED** | A status flag indicating that a node's actual configuration matches its intended configuration. |
| **Cluster 3-State Model** | A framework evaluating each node across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **IaC** | Infrastructure as Code — managing IT infrastructure through machine-readable definition files rather than manual processes. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target machines. |
| **Inventory** | An Ansible concept — a file or list defining which hosts to manage and how to connect to them. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **llama-server** | A lightweight server that runs large language models locally for inference. |
| **Triage** | Quickly assessing and routing tasks to the most appropriate resource — here, handled by `raphael-router`. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:07 PM EST.*
