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

Provisioning state is split across two authoritative files that Ansible reads at playbook runtime:

- **`inventory.json`** — the canonical host-to-address map. Each entry provides the hostname, IP address, and SSH connection parameters. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal IPs, so a node re-address never breaks a playbook.
- **`profile_infra.yaml`** — the role and service definition file. It declares which roles are **defined** (intended), which are **detected** (currently running), and which are **future** (planned). Service assignments like `raphael-router`, `raphael-stt`, `raphael-tts`, and `raphael-rag` are bound to specific role slots here.

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads `profile_infra.yaml` and compares each node's `defined` vs. `detected` roles and services. The logic is straightforward:

```
drift = "DRIFT" if (defined_roles != detected_roles
                     or defined_services != detected_services)
        else "SYNCED"
```

Each node produces a status line such as:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds directly into the Raphael system prompt, giving the AI real-time awareness of infrastructure health. When `DRIFT` is detected, the system surfaces the discrepancy but **never halts automatically** — a human must approve and run the corrective Ansible playbook.

### Key Service Bindings by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Playbook Execution Flow

1. **Author or update** playbooks and role definitions in `~/homelab-iac` on `ai-master`.
2. **Review** `inventory.json` and `profile_infra.yaml` for any role or address changes.
3. **Run** the target playbook explicitly — no automatic execution or halt triggers exist.
4. **Verify** drift status post-run via the `lab-runner` tooling, which re-evaluates defined vs. detected state.

### Address Resolution

All playbooks use variable interpolation from `inventory.json`. For example, a task targeting the Sensory & RAG Hub would reference `${INVENTORY.orin-nano.ip}` rather than a hardcoded address. This pattern applies across all four nodes.

### Drift Monitoring Integration

The `lab-runner` tools (`tools/__init__.py`) load the profile registry at startup via `reload_registry()`. The `build_system_prompt()` function assembles the Cluster 3-State section from live profile data, ensuring the Raphael AI always has current infrastructure context when generating responses or recommendations.

### Design Principles

- **Stateless controller**: `ai-master` runs orchestration, not workloads.
- **No automatic halt**: all infrastructure changes are human-gated.
- **Dynamic resolution**: zero hardcoded IPs in playbooks.
- **Explicit approval**: drift is reported, not auto-remediated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for AI inference. |
| **SSH** | Secure Shell — a protocol for securely connecting to and controlling a remote machine. |
| **YAML** | Yet Another Markup Language — a human-readable data format commonly used for configuration files. |
| **DRIFT** | A status flag indicating that a node's intended (defined) configuration differs from what is actually running (detected). |
| **SYNCED** | A status flag confirming that a node's defined and detected configurations match. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and instructions to automate configuration on target hosts. |
| **Registry** | In this context, the in-memory collection of available tools and their metadata, loaded by `reload_registry()` in the `lab-runner`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:02 AM EST.*
