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

**What it does:** Deploys a custom text-to-speech server on the Raspberry Pi 4 worker. It uses the Piper ONNX model (`en_US-amy-medium`) with `espeak-ng` for phonemization, then applies a custom DSP chain — a +4% pitch lift for a crystalline tone and an 11 ms harmonic shimmer at 18% wet mix — to produce the "Raphael voice." The server exposes a `/health` endpoint and synthesizes WAV audio on demand.

**Deployment flow:**

1. Uses `raw` module (no Python dependency on target) to set the system clock and write the server script.
2. Writes `/opt/piper/server.py` containing the full TTS pipeline: phoneme ID mapping → ONNX inference → DSP post-processing → WAV header assembly.
3. Inference parameters are tuned: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Runtime** | `llama-server` (llama.cpp CUDA) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a 32B-parameter quantized LLM and deploys it as a CUDA-accelerated inference server on the AGX Orin. The systemd unit ensures the service starts only after network and GPU clock services are ready.

**Deployment flow:**

1. Ensures the models directory exists (owned by `maynard`, mode `0755`).
2. Downloads the GGUF model file with a 3600-second timeout.
3. Writes the `llama-server.service` systemd unit with `After=network-online.target jetson-clocks.service`.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Runtime** | `llama-server` (llama.cpp) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys a llama.cpp inference server on the GTX 1080 Ti workstation and configures a tool-calling Jinja chat template for Qwen2.5-Coder. The template enables function/tool calling by injecting structured `<tools>` XML blocks into the system prompt, allowing the model to invoke external capabilities.

**Deployment flow:**

1. Copies the Jinja chat template (`qwen2.5-coder-tools.jinja`) to the models directory, owned by the AI user.
2. Writes the `llama-server.service` systemd unit (`After=network-online.target`).

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from the Orin's TTS dataset directory back to the control node for review. No changes are made on the target.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow two key rules:

- **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades and node migrations without edits.
- **Token-efficient investigation:** Search before reading whole files — use `grep_repo` first to extract matching lines instead of sequential `read_file` calls.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| Raphael AST Mapper | `orin-nano` | `8003` | `raphael-mapper.service` |
| Raphael TTS | `pi4-worker-01` | *(HTTP, port not specified in snippet)* | *(inline server)* |
| LLM Inference (32B) | `orin-nano` | *(llama.cpp default)* | `llama-server.service` |
| LLM Inference (1080 Ti) | `z170n` | *(llama.cpp default)* | `llama-server.service` |

> **Note:** Port `8080` on `sandbox-pi` is reserved — a `python3` service already binds `0.0.0.0:8080`, causing conflicts with container port mappings (documented in `LESSONS.md`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:32 PM EST.*
