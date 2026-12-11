# Node Deep-Dive: ai-master

## Overview

`ai-master` is the homelab's **control plane and Ansible orchestrator**. It is a compact Lenovo ThinkCentre that runs no GPU workloads and hosts no inference models. Instead, it coordinates configuration management across every other node and serves the Raphael web interface—the lab's operational dashboard.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| Node | `ai-master` (`192.168.1.102`) |
| Model | Lenovo ThinkCentre 10T8S2BC00, x86_64 |
| CPU | Intel Core i5-8500T @ 2.10 GHz (6 cores, 6 threads) |
| RAM | 16 GB DDR4-2666 (1 of 2 slots populated; 32 GB max) |
| Storage | 238.5 GB Lenovo NVMe SSD (`nvme0n1`) |
| GPU | Intel UHD Graphics 630 (integrated, no discrete GPU) |
| Network | Intel I219-V Gigabit Ethernet (`eno1`, 1000 Mb/s) |
| BIOS | LENOVO M1UKT28A (2019-02-18) |

**Key takeaway:** This is a low-power, fanless-class box with no CUDA capability. It is deliberately kept off the inference path and used exclusively for orchestration and control tasks.

---

## Roles

| Role | Status |
|------|--------|
| `control-plane` | Defined & Detected |
| `ansible-orchestrator` | Defined & Detected |

No future roles are planned. The node's job is singular: manage the rest of the lab.

---

## Services

### raphael-web

| Property | Value |
|----------|-------|
| Port | `8090` |
| Systemd Unit | `raphael-web.service` |
| State | Enabled & Running |

This is the **Raphael web interface**—the primary UI for interacting with the homelab. It is a user-space service running under the `maynard` account.

---

## Deployment: What Gets Installed

The Ansible playbook `playbooks/ai-master.yml` provisions the node in two phases:

### Phase 1 — Control-Plane Packages

Installed via `apt`:

- **ansible** — the orchestration engine itself, used to push configuration to all other nodes
- **git** — version-control client for pulling/pushing the `homelab-iac` repository
- **python3** and supporting libraries — runtime dependencies for Ansible modules and Raphael tooling

### Phase 2 — Raphael Web Service

The `raphael-web.service` systemd unit is installed and enabled. It binds to port **8090** and serves the Raphael dashboard, which provides:

- A chat interface for interacting with the lab's AI capabilities
- Operational visibility into node status, loaded models, and service health
- Tool invocation routing through the harness state machine

---

## How It Wires Together

### Ansible Orchestration Flow

`ai-master` holds the canonical IaC repository at `~/homelab-iac`. This repo contains:

- **`inventory.json`** — live addresses, SSH ports, and FQDNs for every node
- **`profile_infra.yaml`** — declarative intent: roles, services, hardware specs, and drift status for each node
- **`playbooks/`** — per-node provisioning playbooks (e.g., `ai-master.yml`)

When a configuration change is needed, the operator (or Raphael itself) runs an Ansible playbook from `ai-master`. Ansible SSHes into target nodes and applies the desired state. The `profile_infra.yaml` file acts as the single source of truth—Ansible compares `defined` (intent) against `detected` (reality) to calculate drift.

### RAG & Knowledge Sync

Recent commits show `ai-master` participates in the RAG pipeline:

- **`sync_rag`** — incremental synchronization of documents into the vector database (Qdrant), including deleted document paths
- **OtterWiki integration** — OtterWiki content is synced into RAG and Qdrant on every commit
- **`rag_search`** — inline retrieval when verified lessons match, keeping responses grounded

### Harness State Machine

The tool harness on `ai-master` follows a **4-phase state machine**:

1. **PLAN** — determine what action to take
2. **VALIDATE** — check safety invariants (e.g., `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`)
3. **EXECUTE** — perform the action
4. **UPDATE_STATE** — record the result

Recent hardening added a **2-stage stall abort** for the watchdog, ticket deduplication, max-sequence IDs, and secret redaction—ensuring that automated operations don't hang or leak sensitive data.

### Network Position

`ai-master` sits on the `192.168.1.0/24` management network at `192.168.1.102`. It communicates with:

- **`orin-nano`** — for RAG hub services (Qdrant, STT/TTS, raphael-router)
- **`agx-orin`** — for deep inference requests and Qdrant mirror
- **`maynard-Z170N-Gaming-5`** — for fast tactical inference

It does **not** serve model weights or vector databases locally. All heavy data-plane work is delegated to GPU-equipped nodes.

---

## Drift Status

Per `profile_infra.yaml`:

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | **none** |
| Loaded Models | (empty) |

The node is fully converged—no configuration drift detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire homelab is provisioned declaratively via Ansible playbooks and YAML profiles—no manual SSH configuration. |
| **RAG** | Retrieval-Augmented Generation | `ai-master` syncs documents into Qdrant so Raphael can ground responses in verified knowledge rather than hallucinating. |
| **NVMe** | Non-Volatile Memory Express | The fast SSD interface on `ai-master`; ensures quick playbook execution and responsive web service. |
| **FQDN** | Fully Qualified Domain Name | Used in `inventory.json` to address nodes unambiguously across the network. |
| **SSH** | Secure Shell | The transport Ansible uses to reach every other node for configuration. |
| **YAML** | YAML Ain't Markup Language | The format for `profile_infra.yaml` and all Ansible playbooks—human-readable declarative config. |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Raphael's voice capabilities; hosted on `orin-nano`, orchestrated from `ai-master`. |
| **GPU** | Graphics Processing Unit | `ai-master` has none (integrated Intel UHD 630 only)—this is why it's excluded from inference workloads. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU compute platform; absent on `ai-master`, present on inference nodes. |
| **Drift** | Configuration Drift | The delta between `defined` intent and `detected` reality; `ai-master` reports zero drift. |
| **Systemd** | System and Service Manager | Linux init system; manages `raphael-web.service` lifecycle (start, enable, restart). |
| **NUMA** | Non-Uniform Memory Access | CPU memory architecture; `ai-master` is single-socket (NUMA node0), simplifying scheduling. |
| **MT/s** | Mega Transfers per second | DDR4 speed rating; the 16 GB DIMM runs at 2666 MT/s (configured down from 320

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:09 AM EST.*
