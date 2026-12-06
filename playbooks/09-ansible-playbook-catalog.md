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
6. Writes a systemd unit (`/etc/systemd/system/raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` with `Restart=always` and a 3-second restart delay.
7. Enables and starts the service with `daemon_reload: true`.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes to application source or the systemd unit.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on a Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) with `espeak-ng` for phonemization, then applies custom DSP post-processing — a +4% pitch lift for a youthful/crystalline tone and an 11ms harmonic shimmer at 18% wet mix. The inference scales are tuned for a deadpan delivery (`noise_scale=0.25`), crisp pacing (`length_scale=0.88`), and even cadence (`noise_w=0.30`). Output is raw PCM wrapped in a WAV header, served over HTTP with a `/health` endpoint.

**Deployment flow:**

1. Sets the system clock to a fixed timestamp (deterministic builds).
2. Writes the full `server.py` to `/opt/piper/` via a heredoc.
3. Restarts the service to pick up changes.

The playbook uses `gather_facts: false` and `raw` module for minimal overhead on the constrained Pi hardware.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Service name** | `llama-server` |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large quantized GGUF model file and deploys a `llama.cpp` CUDA inference server as a systemd service on the AGX Orin. The service is ordered after `jetson-clocks.service` to ensure GPU clocks are set before inference begins.

**Deployment flow:**

1. Ensures the models directory exists (owned by `maynard`, mode `0755`).
2. Downloads the ~19.8 GB model file with a 3600-second timeout.
3. Writes the systemd unit and enables the service.

---

### 4. `z170n.yml` — Workstation AI Stack (GTX 1080 Ti)

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Services** | `llama-server`, Qwen2.5-Coder chat template |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys an OpenAI-compatible `llama.cpp` inference server on the GTX 1080 Ti workstation, along with a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling for Qwen2.5-Coder. The template is written to the models directory owned by the `ai_user`.

**Deployment flow:**

1. Copies the Jinja chat template to `{{ models_dir }}/qwen2.5-coder-tools.jinja` (mode `0664`).
2. Writes the `llama-server` systemd unit (ordered after `network-online.target`).

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that fetches two Python scripts (`curate_refs.py`, `filter_pure_sage.py`) from the Orin's TTS dataset directory back to the control node for review. Uses `ansible.builtin.fetch` with `flat: true` to pull files without directory structure.

---

## Design Principles

Per `lab-runner/SKILLS.md`, playbooks follow these conventions:

- **Hardware-agnostic targeting:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
- **Search before reading:** When auditing across playbooks, use `grep_repo` first rather than sequential file reads.
- **Inventory as source of truth:** `hardware_inventory` and `discover_nodes` are the sole source of truth for live hardware specs.

---

## Service Summary Table

| Playbook | Node | Service | Port | Runtime |
|---|---|---|---|---|
| `deploy_mapper.yml` | `orin-nano` | `raphael-mapper` | 8003 | FastAPI + Uvicorn |
| `deploy_tts.yml` | `pi4-worker-01` | Piper TTS server | — | Python HTTP + ONNX |
| `deploy-orin-llm.yml` | `orin-nano` | `llama-server` | — | llama.cpp CUDA |
| `z170n.yml` | `z170n` | `llama-server` | — | llama.cpp (GTX 1080 Ti) |
| `inspect-tts-env.yml` | `orin-nano` | *(inspection only)* | — | `ansible.builtin.fetch` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:08 UTC.*
