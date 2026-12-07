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
7. Enables and starts the service via `daemon_reload: true`.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file-copy changes, ensuring idempotent redeployment.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS voice) |
| **Runtime** | Python `ThreadingHTTPServer` + `onnxruntime` (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server that synthesizes speech using the Piper ONNX model with a hand-tuned DSP pipeline. The server exposes a `/health` endpoint and a synthesis endpoint. It uses `espeak-ng` for IPA phonemization, then runs the ONNX model with tuned scales (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`) for a crisp, deadpan delivery. A post-processing step applies a +4% pitch lift and an 11 ms harmonic shimmer (18% wet mix) to produce the signature "Raphael" voice.

**Deployment flow:**

1. Uses `raw` module (no Python dependency on target) to escalate privileges.
2. Sets system date, then writes `/opt/piper/server.py` inline.
3. The server loads the ONNX model at startup, creates a `ThreadingHTTPServer`, and serves WAV-encoded PCM audio (16-bit, mono) at the model's native sample rate.

---

### 3. `deploy-orin-llm.yml` — LLM Inference Server (AGX Orin)

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large GGUF model file to a shared models directory, then configures a `llama.cpp` CUDA inference server as a systemd service. The unit is ordered after `jetson-clocks.service` to ensure GPU clocks are pinned before inference begins.

---

### 4. `z170n.yml` — Workstation LLM & Chat Template

| Property | Detail |
|---|---|
| **Target host** | `z170n` (GTX 1080 Ti) |
| **Systemd unit** | `/etc/systemd/system/llama-server.service` |
| **Chat template** | `qwen2.5-coder-tools.jinja` (tool-calling) |

**What it does:** Deploys a `llama-server` systemd unit for the GTX 1080 Ti workstation and pushes a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables structured tool/function calling for Qwen2.5-Coder. The template is owned by the `ai_user` with mode `0664`.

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

Per `lab-runner/SKILLS.md`, all playbooks follow these conventions:

- **Hardware-agnostic targeting:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades and node migrations without edits.
- **Search before reading:** When auditing across playbooks, use `grep_repo` first to extract matching lines rather than reading entire files sequentially.
- **Inventory as source of truth:** `hardware_inventory` and `discover_nodes` are the sole source of truth for live hardware specs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:21 AM EST.*
