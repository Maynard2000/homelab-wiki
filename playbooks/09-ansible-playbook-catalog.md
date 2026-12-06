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

**Handlers:** `Reload systemd` (daemon reload) and `Restart raphael-mapper` (service restart) — both triggered by file-copy changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS voice) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server tuned to produce a "youthful/crystalline" voice. It uses `espeak-ng` for IPA phoneme conversion, an ONNX-based Piper model for neural synthesis, and a custom DSP post-processing chain:

- **+4% pitch lift** via linear interpolation for a brighter tone.
- **11 ms harmonic shimmer** (18% wet delay mix) for a subtle "Voice of the World" resonance.
- **Deadpan delivery** via `noise_scale=0.25`, crisp pacing via `length_scale=0.88`, and even cadence via `noise_w=0.30`.

The server exposes a `/health` endpoint and synthesizes WAV audio on demand. It writes raw PCM int16 mono audio wrapped in a RIFF/WAVE header.

**Deployment flow:**

1. Uses `raw` module (no Python dependency on target) to set the system clock and write `server.py` directly.
2. Escalates via `doas`/`sudo` to write files under `/opt/piper/`.
3. The script is self-contained — a single Python file using `http.server`, `numpy`, and `onnxruntime`.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA backend) |
| **Service user** | `maynard` |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Downloads a large quantized GGUF model and deploys it behind `llama-server`, which provides an OpenAI-compatible inference API. The systemd unit orders after `network-online.target` and `jetson-clocks.service` (to ensure GPU clocks are set before inference begins).

**Deployment flow:**

1. Ensures the models directory exists (owned by `maynard`, mode `0755`).
2. Downloads the ~19.8 GB GGUF file via `ansible.builtin.get_url` with a 3600-second timeout.
3. Writes the systemd unit file and enables the service.

---

### 4. `z170n.yml` — Workstation AI Stack (GTX 1080 Ti)

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Components** | `llama-server` (inference), Qwen2.5-Coder chat template |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys an OpenAI-compatible inference server on the GTX 1080 Ti workstation and configures a tool-calling Jinja chat template for Qwen2.5-Coder. The template enables structured function/tool invocation by injecting tool schemas into the system prompt.

**Deployment flow:**

1. Writes `llama-server.service` (root-owned, mode `0644`), ordered after `network-online.target`.
2. Copies a Jinja template (`qwen2.5-coder-tools.jinja`) to the models directory, owned by the AI user, mode `0664`. The template handles tool definitions, system messages, and conversation formatting.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Purpose** | Retrieve TTS dataset curation scripts to the control node |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Destination** | `/tmp/orin-tts-inspect/` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` back to the control node for review. This is a read-only diagnostic tool — it does not modify the target.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow two key rules:

1. **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades, drive swaps, and node migrations without edits.
2. **Search before reading:** When auditing across multiple playbooks, use `grep_repo` first to extract matching lines rather than reading every file sequentially.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| `raphael-mapper` | `orin-nano` | `8003` | `raphael-mapper.service` |
| `llama-server` (Orin) | `orin-nano` | — | `llama-server.service` |
| `llama-server` (z170n) | `z170n` | — | `llama-server.service` |
| Raphael TTS | `pi4-worker-01` | — | (raw script, no unit) |

> **Note on port `8080`:** A known conflict exists on `sandbox-pi` (`192.168.1.99`) where an existing `python3` service already binds `0.0.0.0:8080`, blocking Docker container port mappings to that host port.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:01 UTC.*
