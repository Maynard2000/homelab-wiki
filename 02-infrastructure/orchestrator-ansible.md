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

### Drift Detection Logic

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** roles and services against its **detected** roles and services. The comparison is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line in the format:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state. The `reload_registry()` function ensures the tool registry stays current with any changes to available skills and tools.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |

### Address Resolution

All node addresses use variable interpolation rather than hardcoded values. For example, `${INVENTORY.ai-master.ip}` resolves at runtime from `inventory.json`. This pattern applies uniformly across all four nodes:

- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

This eliminates stale references when IPs change due to DHCP renewals or hardware swaps.

### Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` for fast triage, `raphael-stt`/`raphael-tts` for speech, Qdrant vector database with `raphael-rag`, OtterWiki, and NFS exports. The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) each run `llama-server` but at different tiers — fast tactical inference versus high-context deep reasoning. The `agx-orin` additionally mirrors Qdrant/RAG and handles vision/ML offload.

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from `~/homelab-iac`. Playbooks target nodes defined in `inventory.json` and reference role assignments from `profile_infra.yaml`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` (roles, services, profiles).
2. **Map** connectivity in `inventory.json` (hostnames, IPs, SSH details).
3. **Execute** playbooks manually — no automatic halt or auto-apply.
4. **Verify** drift status via `lab-runner` tooling post-deployment.

### Execution Model

Changes are never applied automatically. The architecture enforces a **manual approval gate**: every infrastructure change requires explicit Ansible playbook invocation. This design choice prevents runaway automation from destabilizing the cluster. The `lab-runner` drift detection provides post-execution verification but does not trigger remediation on its own.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each node role (control plane, sensory hub, GPU tiers)
- Role definitions referenced by `profile_infra.yaml`
- The `ARCHITECTURE.md` canonical reference document

### Integration with Raphael

The `lab-runner` Python tooling bridges Ansible-managed infrastructure state into Raphael's AI context. The `build_system_prompt()` function assembles drift status, node states, and tool registry into the system prompt, ensuring the AI assistant always has accurate, current knowledge of cluster topology and health.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to define desired system state. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | Status flag indicating that a node's defined roles/services don't match what's actually detected running on it. Signals configuration divergence. |
| **SYNCED** | Status flag indicating a node's defined and detected states match — no divergence. |
| **Cluster 3-State Model** | Architecture pattern tracking each node across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector database. |
| **NFS** | Network File System — a protocol allowing remote systems to access shared file storage over a network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services converting audio to text and text to audio, respectively. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **GPU** | Graphics Processing Unit — specialized hardware optimized for parallel computation, used here for AI inference workloads. |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that automatically assigns IP addresses to devices. |
| **SSH** | Secure Shell — cryptographic protocol for secure remote terminal access to systems. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format commonly used for configuration files. |
| **Playbook** | An Ansible file containing ordered tasks/roles to execute against target hosts. |
| **Registry** | In `lab-runner`, the collection of available tools and skills that can be loaded into the AI system prompt. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:26 PM EST.*
