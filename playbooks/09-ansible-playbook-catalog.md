# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes — from a GTX 1080 Ti workstation (`z170n`) to an NVIDIA AGX Orin (`orin-nano`), a Raspberry Pi 4 worker (`pi4-worker-01`), and a sandbox node (`sandbox-pi`). All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

---

## Global Configuration

| Setting | Value | Source |
|---|---|---|
| Default inventory | `/home/maynard/homelab-iac/inventory.ini` | `ansible.cfg` |
| Remote user | `maynard` | `ansible.cfg` |
| Host key checking | Disabled | `ansible.cfg` |
| SSH key (sandbox) | `/home/maynard/.ssh/id_ed25519_homelab` | `LESSONS.md` |

The sandbox inventory (`/home/maynard/.hermes/inventories/sandbox/hosts.yml`) uses a standard `all → children → sandbox / appliance` YAML structure with SSH connections. A known pitfall: play-level list syntax combined with `ansible_connection: local` can cause playbooks to execute locally on `ai-master` instead of SSH-ing to the target at `.99`. Always verify with:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

---

## Playbook Catalog

### 1. `deploy_mapper.yml` — Raphael AST Repo & Web Contract Mapper

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Service name** | `raphael-mapper` |
| **Port** | `8003` |
| **Install directory** | `/opt/raphael-mapper` |
| **Service user** | `raphael` (system user, no login shell) |
| **Runtime** | Python venv → Uvicorn serving FastAPI |

**What it does:** Deploys a FastAPI web application that performs AST (Abstract Syntax Tree) parsing of repositories and web contracts using `tree-sitter` (with JavaScript grammar), `beautifulsoup4`, and `tinycss2`. The service listens on port `8003` on all interfaces.

**Deployment flow:**

1. Creates a dedicated system user `raphael` (`/usr/sbin/nologin`, no home directory).
2. Creates `/opt/raphael-mapper` owned by `raphael`.
3. Creates a Python virtual environment inside the install directory.
4. Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
5. Copies application source from `files/raphael-mapper/` into the install directory.
6. Writes a systemd unit (`/etc/systemd/system/raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` as user `raphael`, with `Restart=always` and `RestartSec=3`.
7. Enables and starts the service via `daemon_reload`.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on the Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) with `espeak-ng` for phonemization, then applies a custom DSP chain:

- **+4% pitch lift** for a youthful/crystalline tone.
- **11 ms harmonic shimmer** (18% wet mix) for a subtle "Voice of the World" echo effect.
- **Synthesis scales:** `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

The server exposes a `/health` endpoint and synthesizes WAV audio on demand. It writes raw PCM with a hand-crafted RIFF/WAVE header (16-bit, mono, native sample rate from the model config).

**Deployment flow:** Uses `raw` module (no Python on target required) to set the system clock, write `server.py` via heredoc, and restart the service. Privilege escalation is resolved at runtime by checking for `doas` first, then `sudo`.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large quantized GGUF model to the models directory (owned by `maynard`, mode `0644`, timeout 3600s), then installs a systemd service that runs `llama-server` with CUDA acceleration. The service is ordered after `jetson-clocks.service` to ensure GPU clocks are set before inference begins.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Chat template** | `qwen2.5-coder-tools.jinja` |

**What it does:** Deploys a `llama-server` systemd unit for the GTX 1080 Ti workstation (ordered after `network-online.target`). Also deploys a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that implements tool-calling support for Qwen2.5-Coder — injecting function signatures as XML `<tools>` blocks into the system prompt so the model can emit structured tool calls.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from the Orin's TTS dataset directory back to the control node for review. Useful for auditing dataset curation logic without SSH-ing in manually.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow these rules:

- **Hardware-agnostic targeting:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades and node migrations without edits.
- **Search before reading:** When auditing across multiple playbooks, use `grep_repo` first to extract matching lines rather than reading every file sequentially.
- **Inventory as source of truth:** `hardware_inventory` and `discover_nodes` are the sole source of truth for live hardware specs.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| Raphael AST Mapper | `orin-nano` | `8003` | `raphael-mapper.service` |
| Raphael TTS | `pi4-worker-01` | *(HTTP, port not specified in playbook)* | *(managed via raw restart)* |
| llama-server (32B) | `orin-nano` | *(default llama.cpp)* | `llama-server.service` |
| llama-server (1080 Ti) | `z170n` | *(default llama.cpp)* | `llama-server.service` |

> **Note on port `8080`:** A lesson from `LESSONS.md` records that `sandbox-pi` (`192.168.1.99`) already has a `python3` service listening on `0.0.0.0:8080`, causing `address already in use` conflicts when deploying Docker containers that attempt to bind to it.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 07:59 PM EST.*
