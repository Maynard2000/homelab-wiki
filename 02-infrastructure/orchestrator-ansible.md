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

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** versus **detected** state across two dimensions:

- **Roles** — what services a node is *supposed* to run vs. what it *actually* runs.
- **Services** — declared service assignments vs. live service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it's `SYNCED`. This check is performed programmatically:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=...
```

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster health.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Role Slot Detail

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **Qdrant** — vector database for RAG
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The `agx-orin` mirrors Qdrant/RAG for redundancy and handles vision/ML offload workloads alongside deep reasoning via `llama-server`.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is strict: **no automatic halt** — the system never blocks or pauses on its own. Changes are gated by human-approved playbook execution, not by automated circuit breakers.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variables rather than raw IPs:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This means `inventory.json` is the single place to update when a node's address changes. No playbook edits required.

### Drift Detection Integration

The drift detection logic lives in `lab-runner/tools/__init__.py` and runs as part of the Raphael tool registry. On initialization, `reload_registry()` loads all tools, and `build_system_prompt()` assembles the current cluster state into the AI's context window. This creates a feedback loop:

1. Ansible provisions nodes per `profile_infra.yaml`
2. `lab-runner` detects defined vs. detected state
3. Drift status feeds into Raphael's system prompt
4. Raphael can reason about cluster health and suggest remediation

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot
- Inventory and profile definitions
- Architecture documentation (`ARCHITECTURE.md`)

The `lab-runner` directory contains the Python tooling that bridges Ansible state with Raphael's AI reasoning capabilities.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing machines to share files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing servers and networks through code files rather than manual configuration. |
| **DRIFT** | A status flag indicating a node's actual configuration has diverged from its intended (defined) configuration. |
| **SYNCED** | A status flag confirming a node's actual configuration matches its intended configuration. |
| **Cluster 3-State Model** | The pattern of tracking each node's *defined* roles, *detected* (actual) roles, and *future* (planned) roles. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Playbook** | An Ansible file containing ordered tasks that automate server configuration and deployment. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:37 PM EST.*
