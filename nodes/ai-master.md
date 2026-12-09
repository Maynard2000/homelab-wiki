# Node Deep-Dive: ai-master

## Overview

`ai-master` is the homelab's **control plane and Ansible orchestrator**. It is a compact Lenovo ThinkCentre that runs no GPU workloads itself; instead, it coordinates configuration management across every other node and hosts the Raphael web interface that serves as the lab's operational dashboard.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| `ai-master` (`192.168.1.102`) | Lenovo ThinkCentre 10T8S2BC00, x86_64 |
| CPU | Intel Core i5-8500T @ 2.10 GHz (6 cores, 6 threads) |
| RAM | 16 GB DDR4-2666 (1 of 2 slots populated; 32 GB max) |
| Storage | 238.5 GB Lenovo NVMe SSD (nvme0n1) |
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

- **ansible** — the orchestration engine itself
- **git** — for pulling IaC repo changes

### Phase 2 — Raphael Runner

The `raphael-web.service` systemd unit is deployed and enabled, binding to port **8090**. This serves the web dashboard that operators use to monitor lab health, trigger Ansible runs, and interact with the AI stack.

---

## How It Wires Together

### Orchestration Flow

1. **Ansible inventory** (`~/homelab-iac/inventory.json`) defines every node in the lab, including `ai-master` itself.
2. The playbook `playbooks/ai-master.yml` targets `hosts: ai-master` and runs locally—this node orchestrates itself and, via SSH, the rest of the fleet.
3. Each downstream node has its own playbook (e.g., `playbooks/z170n.yml`, `playbooks/agx-orin.yml`) that deploys services like `llama-server` on GPU-equipped machines.

### Data Flow

- `ai-master` does **not** host any inference models (`loaded_models: []`).
- Inference workloads run on:
  - `maynard-Z170N-Gaming-5` — GTX 1080 Ti, serving `qwen2.5-coder-7b` on port 8080
  - `agx-orin` — Jetson AGX Orin, serving `Qwen4-35B-A3B-UD-IQ4_XS` on port 8080
- `ai-master` coordinates deployments to these nodes but routes no inference traffic through itself.

### Network Topology

| Node | IP | Role |
|------|----|------|
| `ai-master` (`192.168.1.102`) | Control plane | Orchestration + Raphael UI |
| `maynard-Z170N-Gaming-5` | Tier-1 inference | Bare-metal GPU serving |
| `agx-orin` | Tier-2 inference | Edge AI / deep strategy |

All nodes communicate over the `192.168.1.0/24` LAN. Ansible reaches downstream nodes via SSH on their registered ports.

---

## Recent Changes

Recent commits show active development on the orchestrator layer:

- **4-zone KV cache architecture** with thread lifecycle and context-aware `create_tool` gating
- **Tool parse/lint error cap** at 2 consecutive retries in the harness
- **Wiki guard** improvements: mobile table linter, centralized path/markdown linting, defensive JSON/Markdown parsing

These changes refine how `ai-master`'s Raphael runner manages tool invocations and maintains wiki integrity—keeping the control plane reliable as the lab grows.

---

## Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | **none** |

The node is fully aligned between declared intent and observed reality. No remediation needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:30 AM EST.*
