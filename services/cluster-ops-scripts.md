# Cluster Operations & Monitoring Scripts

## Overview

The homelab maintains a suite of operational tools and an Ansible playbook for monitoring cluster health, temperature sensors, Docker container status, and uptime across all nodes. These tools live primarily in the `lab-runner/tools/` directory and are orchestrated through a shared node inventory (`~/lab-runner/inventory.json`), enabling fast, parallel diagnostics without manual SSH into each machine.

---

## 1. What Is Installed & Configured

| Component | Location | Purpose |
|-----------|----------|---------|
| `cluster_health.py` | `lab-runner/tools/` | Role-aware health check |
| `cluster_temps.py` | `lab-runner/tools/` | CPU & GPU temperature readings |
| `check_docker.py` | `lab-runner/tools/` | Docker service & containers |
| `cluster_uptime.py` | `lab-runner/tools/` | Uptime & 1-min load average |
| `audit_node.py` | `lab-runner/tools/` | Read-only baseline & disk audit |
| `discover_nodes.py` | `lab-runner/tools/` | LAN scan to populate inventory |
| `cluster-health.yml` | `homelab-iac/playbooks/` | Ansible uptime/disk/memory checks |
| `inventory.json` | `~/lab-runner/` | Central node registry |

All Python tools share a common architectural pattern: they read `~/lab-runner/inventory.json`, fan out SSH connections in parallel using `concurrent.futures.ThreadPoolExecutor` (max 8 workers), and return formatted text results. Each tool exposes a `run(**kwargs)` entry point, indicating they are designed to be called by the lab-runner orchestration layer rather than invoked directly from the command line.

---

## 2. What Each Tool Does

### `cluster_health.py`

Performs a fast, read-only health check across all discovered cluster nodes. For each node it:

- **Detects the init system** (systemd, etc.) to determine which services to query.
- **Checks core service status** — Docker, and any other role-critical services.
- **Reports disk usage**, memory pressure, and general system vitals.
- **Is role-aware**, meaning it adapts its checks based on what each node is configured to do (e.g., a GPU node gets different scrutiny than a pure compute node).

### `cluster_temps.py`

Reports CPU and GPU temperatures in Celsius across all discovered cluster nodes. This is the go-to tool for thermal monitoring — useful for spotting a fan failure or a node running hot before thermal throttling kicks in.

### `check_docker.py`

Checks the status of the Docker service and lists running containers on all cluster nodes. This gives a quick fleet-wide view of container health without SSH-ing into each machine individually.

### `cluster_uptime.py`

Reports uptime and 1-minute load average across all nodes in `inventory.json`. A simple but effective way to catch unexpected reboots or sustained high load.

### `audit_node.py`

Runs a safe, read-only baseline and disk audit on a target node. Unlike the fleet-wide tools, this is designed for deep-diving into a single node's configuration and storage state.

### `discover_nodes.py`

Scans the local LAN to discover SSH-accessible cluster nodes. It detects each node's OS, init system, hardware specs, RAM, GPU, and Docker status, then updates both `inventory.json` and `inventory.md`. This is the tool that bootstraps the inventory — run it after adding new hardware to the lab.

### `cluster-health.yml` (Ansible Playbook)

An Ansible playbook in `homelab-iac/playbooks/` that performs uptime, disk, and memory checks across the cluster. This serves as an alternative or complement to the Python-based `cluster_health.py`, useful when you want to leverage Ansible's idempotent execution model.

---

## 3. How It Is Deployed & Wired Together

### Inventory-Driven Architecture

The entire tool suite is inventory-driven. The central file `~/lab-runner/inventory.json` acts as the single source of truth for which nodes exist and how to reach them. The workflow is:

1. **Discovery** — `discover_nodes.py` scans the LAN, populates `inventory.json` with node details (hostname, IP, OS, hardware, Docker status).
2. **Execution** — Each monitoring tool reads `inventory.json`, extracts node addresses, and fans out SSH connections in parallel (up to 8 concurrent workers via `ThreadPoolExecutor`).
3. **Reporting** — Results are returned as formatted text, ready for display or further processing by the orchestration layer.

### Orchestration Layer

The tools are not designed for direct CLI invocation. Instead, they expose a `run(**kwargs)` entry point that the lab-runner orchestration layer calls. This means:

- The orchestrator can invoke tools programmatically, passing arguments as keyword arguments.
- Results flow back through the orchestrator, which can aggregate, filter, or route them as needed.
- Tools can be composed — for example, running `discover_nodes` followed by `cluster_health` as a single workflow.

### Recent Orchestration Enhancements

Recent commits have added significant capabilities to the orchestration layer:

- **4-zone KV cache architecture** — The orchestrator now uses a four-zone key-value cache for efficient state management across tool invocations.
- **Thread lifecycle management** — Improved control over the thread pool used for parallel SSH fan-out.
- **Context-aware `create_tool` gate** — The `create_tool` function (used only when explicitly asked to build a new tool) is now gated by context checks to prevent accidental invocation.
- **Tool error capping** — The harness now caps consecutive tool parse/lint errors at 2 retries, preventing runaway error loops during automated operations.

### Ansible Integration

The `cluster-health.yml` playbook in `homelab-iac/playbooks/` provides an Ansible-native path for cluster health checks. It covers uptime, disk usage, and memory — complementary to the Python tools and useful for operators who prefer Ansible's declarative approach or need to run checks from a control node that already has Ansible configured.

### Service Bringup SOP

When deploying new services to monitored nodes, the homelab follows a documented Service Bringup SOP (`homelab-iac/runbooks/service-bringup-sop.md`). Key pre-flight steps include:

- **Node selection** based on service requirements (CPU, RAM, GPU).
- **Memory/VRAM budget** verification.
- **Port availability** confirmation.
- **Secrets handling** for any credentials the service needs.

This SOP ensures that new services are placed correctly and that the monitoring tools (which are role-aware) can properly track them after deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:01 PM EST.*
