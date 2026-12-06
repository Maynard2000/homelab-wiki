# Ansible Playbook Catalog

## Overview

The homelab-iac repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes — from a GTX 1080 Ti workstation (`z170n`) to an NVIDIA AGX Orin (`orin-nano`, `sandbox-pi`) and Raspberry Pi workers. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

1. Creates a dedicated system user `raphael`.
2. Creates `/opt/raphael-mapper` and a Python virtual environment inside it.
3. Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
4. Copies application source from `files/raphael-mapper/` into the install directory.
5. Writes a systemd unit (`/etc/systemd/system/raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` with `Restart=always` and a 3-second restart delay.
6. Enables and starts the service. Handlers manage systemd reload and restart on file changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |

**What it does:** Deploys a custom text-to-speech server that synthesizes speech using the Piper ONNX model with Raphael-specific DSP tuning. The server exposes a `/health` endpoint and a synthesis endpoint.

**Key tuning parameters baked into the server:**

| Parameter | Value | Effect |
|---|---|---|
| Pitch lift | +4% | Youthful/crystalline tone |
| Harmonic shimmer | 11ms delay, 18% wet | Subtle echo ("Voice of the World") |
| `noise_scale` | 0.25 | Deadpan delivery |
| `length_scale` | 0.88 | Crisp pacing |
| `noise_w` | 0.30 | Even cadence |

**Deployment flow:** Uses `raw` module with privilege escalation (`doas` or `sudo`) to set the system clock, write the Python server script, and restart the service. The pipeline converts text → IPA phonemes (via `espeak-ng`) → phoneme IDs → ONNX inference → DSP post-processing → WAV output.

---

### 3. `deploy-orin-llm.yml` — LLM Inference on AGX Orin

| Property | Detail |
|---|---|
| **Target host** | AGX Orin node |
| **Model** | Qwen2.5-32B-Instruct Q4_K_M GGUF (~19.8 GB) |
| **Service** | `llama-server` (systemd) |
| **Dependencies** | `network-online.target`, `jetson-clocks.service` |

**What it does:** Downloads a large GGUF model file to a shared models directory, then creates a systemd service running `llama-server` (llama.cpp CUDA inference) optimized for the AGX Orin's GPU. The service depends on network availability and Jetson clock management.

---

### 4. `z170n.yml` — LLM Inference on GTX 1080 Ti Workstation

| Property | Detail |
|---|---|
| **Target host** | `z170n` |
| **Service** | `llama-server` (systemd) |
| **GPU** | GTX 1080 Ti |

**What it does:** Deploys an OpenAI-compatible inference server via llama.cpp on the 1080 Ti workstation. Also deploys a custom Jinja chat template (`qwen2.5-coder-tools.jinja`) that enables tool-calling support for Qwen2.5-Coder, injecting function signatures into the system prompt.

---

### 5. `inspect-tts-env.yml` — TTS Dataset Inspection

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight utility playbook that fetches two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from the Orin node to the control node for local inspection. Uses `ansible.builtin.fetch` with `flat: true`.

---

## Design Principles

- **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
- **Idempotent systemd management:** All services use `daemon_reload: true` and handler-based restarts to avoid unnecessary downtime.
- **Pre-flight validation:** Always ping the target inventory group before running staging playbooks to catch connection misconfigurations early.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:54 UTC.*
