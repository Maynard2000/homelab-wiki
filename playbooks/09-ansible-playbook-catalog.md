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

### 2. `deploy-orin-llm.yml` — Qwen2.5-32B Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Service name** | `llama-server` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Models directory** | `{{ models_dir }}` (owned by `maynard`) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Downloads a large quantized GGUF model file and deploys a `llama.cpp` CUDA inference server as a systemd service. The unit is ordered `After=network-online.target jetson-clocks.service`, ensuring GPU clocks are pinned before inference begins.

**Deployment flow:**

1. Ensures the models directory exists (`mode: 0755`, owned by `maynard`).
2. Downloads the ~19.8 GB GGUF file via `ansible.builtin.get_url` with a 3600-second timeout.
3. Writes the `llama-server.service` systemd unit with CUDA acceleration.

---

### 3. `z170n.yml` — GTX 1080 Ti Workstation (LLM + Chat Template)

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Services** | `llama-server`, Qwen2.5-Coder tool-calling template |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |

**What it does:** Deploys a `llama.cpp` OpenAI-compatible inference server on the GTX 1080 Ti workstation and pushes a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool/function calling. The template is written to `{{ models_dir }}` owned by `{{ ai_user }}` with mode `0664`.

**Deployment flow:**

1. Writes the Jinja chat template with embedded tool-signature XML blocks for structured function calling.
2. Writes the `llama-server.service` systemd unit (`After=network-online.target`, owned by `root`).

---

### 4. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper/` |
| **Voice model** | `en_US-amy-medium.onnx` |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |

**What it does:** Deploys a custom text-to-speech server with hand-tuned DSP for a "crystalline" voice profile. The server uses `espeak-ng` for phonemization, an ONNX model for synthesis, and a custom `apply_raphael_dsp` function that applies a +4% pitch lift and an 11 ms harmonic shimmer (18% wet mix). Synthesis parameters are tuned for a deadpan, crisp delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).

**Deployment flow:**

1. Uses `raw` module with `doas`/`sudo` privilege escalation.
2. Sets system clock to a fixed date.
3. Writes the full `server.py` to `/opt/piper/` inline.
4. The server exposes a `/health` endpoint and synthesizes WAV audio on demand.

---

### 5. `inspect-tts-env.yml` — Dataset Curation Script Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that fetches `curate_refs.py` and `filter_pure_sage.py` from the Orin's TTS dataset directory back to the control node for review. Uses `ansible.builtin.fetch` with `flat: true`.

---

## Design Principles

Per `lab-runner/SKILLS.md`, all playbooks follow two core rules:

1. **Hardware-agnostic playbooks** — Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
2. **Token-efficient investigation** — When auditing across playbooks, use `grep_repo` first rather than reading files sequentially.

---

## Port & Service Summary

| Service | Host | Port | Systemd Unit |
|---|---|---|---|
| Raphael AST Mapper | `orin-nano` | `8003` | `raphael-mapper.service` |
| llama-server (32B) | `orin-nano` | — | `llama-server.service` |
| llama-server (1080 Ti) | `z170n` | — | `llama-server.service` |
| Raphael TTS | `pi4-worker-01` | — | Inline HTTP server |

> **Note:** Port `8080` on `sandbox-pi` is occupied by an existing `python3` service — binding a container to it will fail with `address already in use`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:48 AM EST.*
