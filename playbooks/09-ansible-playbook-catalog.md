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
| **Model** | `en_US-amy-medium.onnx` (Piper voice model) |
| **Runtime** | Python `ThreadingHTTPServer` with `onnxruntime` (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on the Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) via `onnxruntime` with CPU execution, and `espeak-ng` for IPA phoneme conversion. The server applies a custom DSP pipeline — a +4% pitch lift and an 11 ms harmonic shimmer (18% wet mix) — to produce a distinctive "Raphael" voice. Synthesis parameters are tuned for a deadpan, crisp delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).

**Deployment flow:**

1. Uses `raw` module (no fact gathering) to set the system clock and write `/opt/piper/server.py` in a single privileged shell block.
2. The server exposes a `/health` endpoint and a synthesis endpoint that returns WAV audio (16-bit PCM, mono).
3. The script is self-contained: phoneme mapping, DSP post-processing, and WAV header construction all live in one file.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA backend) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large quantized GGUF model to a shared models directory, then creates and enables a systemd service that runs `llama-server` with CUDA acceleration on the AGX Orin. The service is ordered after `jetson-clocks.service` to ensure the GPU is clocked appropriately before inference begins.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template Deployment

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Chat template** | `qwen2.5-coder-tools.jinja` (tool-calling Jinja template) |

**What it does:** Deploys a `llama-server` systemd unit for OpenAI-compatible inference on the GTX 1080 Ti workstation. Also pushes a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables structured tool/function calling for Qwen2.5-Coder, deployed to the models directory owned by the AI user.

---

### 5. `inspect-tts-env.yml` — TTS Dataset Curation Script Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from the Orin's TTS dataset directory back to the control node for review. No facts are gathered; it runs as a quick one-shot retrieval.

---

### 6. `tune-agx-architect.yml` — AGX Architecture Tuning

This is the most recently changed playbook in the repository (per Git history). Its full contents were not available in the current snapshot, but its filename indicates it performs architecture-specific tuning on the AGX Orin node.

---

## Design Principles

| Principle | Implementation |
|---|---|
| **Hardware-agnostic playbooks** | Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits. |
| **Search before reading** | When auditing across playbooks, use `grep_repo` first to extract matching lines instead of reading every file sequentially. |
| **Dedicated service users** | Services like `raphael-mapper` run under system users with no login shell, minimizing attack surface. |
| **Idempotent venv creation** | The `creates` parameter on `python3 -m venv` prevents redundant environment rebuilds. |
| **Handler-driven restarts** | File copies and systemd unit writes use `notify` to batch restarts, avoiding unnecessary service interruptions during multi-task runs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 07:54 PM EST.*
