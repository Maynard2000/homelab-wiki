# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven **IaC** (Infrastructure as Code) collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

**What it does:** Deploys a FastAPI web application that performs **AST** (Abstract Syntax Tree) analysis and web contract mapping. The playbook:

- Creates a dedicated system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs dependencies: `fastapi`, `uvicorn`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a **systemd** unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Service path** | `/opt/piper/server.py` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python HTTP server (`ThreadingHTTPServer`) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook:

- Writes a self-contained Python server (`/opt/piper/server.py`) that loads an ONNX-based Piper voice model via `onnxruntime`.
- Uses `espeak-ng` for IPA phoneme conversion, then feeds phoneme IDs into the ONNX inference session.
- Applies custom **DSP** (Digital Signal Processing) tuning: a +4% pitch lift for a youthful/crystalline tone and an 11 ms harmonic shimmer at 18% wet mix.
- Inference scales are tuned for a deadpan, crisp delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).
- Exposes a `/health` endpoint and synthesizes WAV audio on demand.
- Sets the system clock to a fixed date (`2026-12-03 01:57:24`) as part of the deployment step.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py` and `filter_pure_sage.py`) from `orin-nano` back to the control node. This is used to review and audit the TTS training dataset pipeline without SSH-ing into the node interactively.

---

## How It All Wires Together

1. **Control node** (`ai-master`) holds the `homelab-iac` repo and `ansible.cfg`.
2. **Inventory** (`inventory.ini` or sandbox `hosts.yml`) maps hostnames to IPs and SSH credentials.
3. Each playbook targets a specific host, uses `become: true` for privilege escalation, and deploys services as isolated **systemd** units.
4. **Handlers** ensure idempotent restarts — services only bounce when files actually change.
5. Hardware-agnostic patterns are enforced: playbooks use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) rather than hardcoded paths.
6. `profile_infra.yaml` declares intended roles; `~/homelab-iac/hardware/<node>.yaml` is the sole source of truth for hardware specs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is provisioned declaratively via Ansible playbooks — no manual SSH setup. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a tool that parses code into ASTs using `tree-sitter` for structural analysis. |
| **TTS** | Text-to-Speech | `deploy_tts.yml` stands up a custom voice synthesis server using ONNX models. |
| **DSP** | Digital Signal Processing | The TTS server applies pitch-shifting and harmonic shimmer to shape the voice character. |
| **SSH** | Secure Shell | All Ansible communication with remote nodes uses SSH with a dedicated Ed25519 key. |
| **YAML** | YAML Ain't Markup Language | The configuration and inventory format used throughout Ansible and systemd units. |
| **API** | Application Programming Interface | The mapper service exposes a FastAPI web API; the TTS server exposes a `/health` endpoint. |
| **ONNX** | Open Neural Network Exchange | The TTS model is exported in ONNX format for portable CPU inference via `onnxruntime`. |
| **IPA** | International Phonetic Alphabet | `espeak-ng` converts text to IPA phonemes, which are then mapped to model input IDs. |
| **WAV** | Waveform Audio File Format | The TTS server outputs raw PCM wrapped in a RIFF/WAV header for playback. |
| **DSP** | Digital Signal Processing | Post-processing (pitch lift, shimmer) is applied in NumPy before encoding to WAV. |
| **UUID** | Universally Unique Identifier | Used in filesystem mount references to avoid device-name fragility across reboots. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:03 AM EST.*
