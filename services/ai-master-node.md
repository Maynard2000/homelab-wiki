# AI Master Node — Deep Dive

## Overview

The **AI Master Node** (`ai-master`) is the control plane and Raphael runner host in the homelab cluster. It serves as the orchestration brain — running Ansible, hosting the Raphael web runner (a FastAPI-based AI agent interface), and managing user-level systemd services. It is a compact Lenovo ThinkCentre with an Intel i5-8500T, 16 GB RAM, and integrated UHD Graphics 630 (no discrete GPU), making it a CPU-only orchestration node rather than an inference node.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| **Node** | `ai-master` (`192.168.1.102`) |
| **Chassis** | Lenovo ThinkCentre (10T8S2BC00, board 312D) |
| **CPU** | Intel Core i5-8500T @ 2.10 GHz (6c/6t, max 3.5 GHz) |
| **RAM** | 16 GB DDR4-2666 (SK Hynix, single DIMM) |
| **Storage** | 238.5 GB Lenovo NVMe 2280S SSD |
| **GPU** | Intel UHD Graphics 630 (integrated) |
| **Network** | Intel I219-V GbE (`eno1`, 1000 Mb/s) |
| **BIOS** | LENOVO M1UKT28A (2019-02-18) |

> **Note:** The second DIMM slot (ChannelB-DIMM0) is empty, leaving a clear upgrade path to 32 GB. There is no discrete GPU, so all AI inference workloads are routed to other nodes (e.g., `z170n` with a GTX 1080 Ti running `llama-server`).

---

## What Is Installed & Configured

The node is provisioned via the Ansible playbook `homelab-iac/playbooks/ai-master.yml`. Here's what it sets up:

### 1. Control-Plane Packages

Installed via `apt`:

| Package | Purpose |
|---------|---------|
| `ansible` | Infrastructure-as-code orchestration engine |
| `git` | Version control for repo operations |
| `jq` | JSON processing for tool pipelines |
| `python3-venv` | Python virtual environment support |

### 2. Directory Structure

The playbook creates the following directories under user `mayn`:

- `~/homelab-iac/` — cloned infrastructure repo
- `~/ Raphael/` — Raphael web runner application root
- `~/ Raphael/venv/` — Python virtualenv for Raphael dependencies

### 3. Raphael Web Runner

The primary service on this node is **`raphael-web.service`**, a user-level systemd unit:

- **Port:** `8090`
- **State:** enabled and running
- **Framework:** FastAPI-based AI agent interface
- **Role:** Serves as the Raphael orchestration brain — accepting tasks, dispatching tools, and coordinating multi-node work

The service is defined in `profile_infra.yaml` with:

```yaml
services:
  - name: raphael-web
    port: '8090'
    unit: raphael-web.service
    state: enabled
```

### 4. Role Assignments

Per `profile_infra.yaml`, the node carries these roles:

- **Defined roles:** `control-plane`, `ansible-orchestrator`
- **Detected roles:** `control-plane`, `ansible-orchestrator`
- **Future roles:** none planned
- **Drift:** none — defined and detected state are in sync

---

## How It's Wired Together

### Deployment Flow

1. **Provisioning:** The playbook `homelab-iac/playbooks/ai-master.yml` targets `hosts: ai-master` and installs packages, creates directories, and configures the Raphael environment.
2. **Service Management:** `raphael-web.service` runs as a user-level systemd unit on port `8090`. It is enabled at boot and monitored for state.
3. **Orchestration:** From this node, Ansible playbooks are executed against other cluster nodes (workers, appliances, Pi-hole, etc.) using the `homelab-iac` inventory.

### Recent Capability Additions

Recent commits have expanded the node's tooling:

- **`reset_sandbox` tool** — A verified tool for immutable overlayroot resets. It passes the `homelab-iac` `inventory.ini` and verifies boot timestamp changes to confirm the reset succeeded. This tool is gated behind the mutating-tools confirmation gate.
- **180s hang-watchdog** — A background watchdog wired into task heartbeats and the ticket engine, ensuring stalled tasks are detected and escalated.
- **Hardened tool creation** — `create_tool` now includes fence/think stripping and syntax retry logic for more robust tool generation.

### Data Flow Summary

```
User → Raphael Web (:8090) → Task Engine → Tool Dispatch
                                         ↓
                              Ansible Playbooks → Cluster Nodes
                                         ↓
                              Telemetry & Ticket Engine
                              (180s hang-watchdog)
```

### Service Bringup SOP

Per the standard operating procedure in `wiki.home/runbooks/service-bringup-sop.md`:

1. Select the target node
2. Prepare the service directory (`/opt/<service>`)
3. Deploy via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. Start and enable the service via systemd
5. Verify health checks and review logs
6. Commit changes to `homelab-iac` and update the wiki

---

## Key Facts at a Glance

- **No GPU** — all inference is offloaded; this node is pure orchestration
- **Single service** — `raphael-web` on port `8090` is the only defined service
- **Zero drift** — declared state matches detected state perfectly
- **Upgrade path** — empty DIMM slot allows 32 GB total RAM
- **Probed:** 2026-12-06T08:51:43Z

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:37 AM EST.*
