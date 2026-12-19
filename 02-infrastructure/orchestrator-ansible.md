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

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares **defined** vs. **detected** roles and services. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state. If a node's detected roles diverge from what's defined in `profile_infra.yaml`, the system surfaces `DRIFT` — prompting manual review rather than automatic remediation.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill/tool definitions |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **Qdrant** — vector database for RAG
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The `agx-orin` node mirrors Qdrant/RAG for redundancy and handles vision/ML offload workloads alongside high-context deep reasoning via `llama-server`.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Execute** the relevant playbook — no automatic triggers or halt-on-drift.
4. **Verify** drift status via the 3-State comparison in `lab-runner`.

### Port & Service Wiring

Service addresses are never hardcoded. Playbooks reference inventory variables:

- `${INVENTORY.ai-master.ip}` → control plane
- `${INVENTORY.orin-nano.ip}` → sensory/RAG hub
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → Tier-1 inference
- `${INVENTORY.agx-orin.ip}` → Tier-2 deep reasoning

This means if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks and service configs resolve dynamically.

### Stateless Controller Principle

`ai-master` runs `raphael-web` and hosts the Ansible repository, but is deliberately kept free of heavy workloads. This ensures the control plane remains responsive even during large-scale provisioning operations targeting GPU nodes.

### No Automatic Halt Policy

A critical design decision: drift detection **never** triggers an automatic halt or rollback. When `DRIFT` is detected, the system flags it for human review. All corrective actions require explicit playbook approval. This prevents cascading failures from misconfigured automation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing machines to share files over a network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's detected state differs from its defined/intended state. |
| **SYNCED** | A status flag indicating that a node's detected state matches its defined/intended state. |
| **Cluster 3-State Model** | An architecture pattern evaluating each node across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to machines. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:05 PM EST.*
