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
7. Enables and starts the service with `daemon_reload: true`.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes, ensuring zero-downtime redeploys.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS voice) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server tuned for a "youthful/crystalline" voice profile. It uses `espeak-ng` for IPA phonemization, then feeds phoneme IDs into a Piper ONNX model via `onnxruntime`. A custom DSP post-processing step applies a +4% pitch lift and an 11 ms harmonic shimmer (18% wet mix) to produce the signature "Raphael" voice. The server exposes a `/health` endpoint and synthesizes WAV audio on demand.

**Key synthesis parameters:**

| Parameter | Value | Effect |
|---|---|---|
| `noise_scale` | 0.25 | Deadpan, low randomness |
| `length_scale` | 0.88 | Crisp, slightly fast delivery |
| `noise_w` | 0.30 | Even cadence |
| Pitch lift | +4% | Youthful tone |
| Shimmer delay | 11 ms @ 18% wet | Harmonic richness |

**Deployment flow:** The playbook uses `raw` (no Python dependency on target) to write the entire `server.py` inline, sets the system clock, and restarts the service. This is a "push-and-go" pattern — no separate source files are copied.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA build) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large quantized GGUF model to a shared models directory, then configures and starts a `llama-server` systemd service for CUDA-accelerated inference on the AGX Orin's GPU. The service ordering ensures GPU clocks are set (`jetson-clocks.service`) and network is up before inference begins.

---

### 4. `z170n.yml` — Workstation AI Stack (GTX 1080 Ti)

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Components** | `llama-server` systemd unit + Qwen2.5-Coder tool-calling Jinja template |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys an OpenAI-compatible inference server on the GTX 1080 Ti workstation and installs a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables structured tool/function calling. The template injects tool definitions as XML-tagged JSON into the system prompt, allowing the model to emit structured tool calls during conversations.

---

### 5. `inspect-tts-env.yml` — TTS Dataset Inspection

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight diagnostic playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node for local inspection. Useful for auditing TTS training data quality without SSH-ing into the node manually.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow these rules:

- **Hardware-agnostic targeting:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
- **Search before reading:** Use `grep_repo` first to extract matching lines across playbooks rather than reading every file sequentially.
- **Inventory as source of truth:** `hardware_inventory` and `discover_nodes` are the sole source of truth for live hardware specs.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` | 8003 | `raphael-mapper.service` |
| `llama-server` (Orin) | `orin-nano` | — | `llama-server.service` |
| `llama-server` (z170n) | `z170n` | — | `llama-server.service` |
| TTS server | `pi4-worker-01` | — | Managed via `doas`/`sudo` |

> **Note:** Port `8080` on `sandbox-pi` is already occupied by an existing `python3` service — avoid binding containers to it (documented in `LESSONS.md`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:55 UTC.*
