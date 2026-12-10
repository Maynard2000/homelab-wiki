# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

**What it does:** Deploys a FastAPI web application that performs AST (Abstract Syntax Tree) analysis and web contract mapping. The playbook:

- Creates a dedicated system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Data flow:** HTTP requests hit port `8003` → Uvicorn → FastAPI app (`main:app`) → tree-sitter parsers for AST analysis.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` |
| **Runtime** | Python HTTP server (stdlib `ThreadingHTTPServer`) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech synthesis server tuned for the "Raphael" voice character. The playbook:

- Writes a self-contained Python server (`/opt/piper/server.py`) that uses `onnxruntime` with the Piper ONNX model.
- Converts text → IPA phonemes via `espeak-ng`, maps them to model IDs, and runs inference.
- Applies custom DSP post-processing: +4% pitch lift for a crystalline tone, plus an 11 ms harmonic shimmer (18% wet mix) for character.
- Inference scales are tuned for a deadpan, crisp delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).
- Outputs 16-bit mono WAV audio via a simple HTTP GET endpoint with a `/health` check.

**Data flow:** HTTP GET with text → `espeak-ng` IPA conversion → phoneme ID mapping → ONNX inference → DSP post-processing → WAV bytes returned.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node using `ansible.builtin.fetch`. Used for auditing and iterating on TTS training data pipelines without SSH-ing into the node manually.

---

### 4. `deploy-orin-llm.yml` — LLM Server on Orin

Referenced in the repository for compiling and deploying `llama-server` on Orin-class hardware. The playbook handles CMake compilation of the llama.cpp inference engine.

---

## Service Bring-Up SOP

Per the runbook (`wiki.home/runbooks/service-bringup-sop.md`), deploying any new service follows this sequence:

1. **Select target node** — choose from the fleet (`orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy via Ansible** — run the corresponding playbook from `~/homelab-iac/playbooks/`.
4. **Start & enable** — ensure systemd (or OpenRC) has the unit active.
5. **Verify** — health check, review logs, rollback if needed.
6. **Post-deploy hygiene** — commit to `homelab-iac`, update wiki.

---

## Known Pitfalls & Lessons

- **Sandbox inventory syntax:** Play-level list syntax + `ansible_connection: local` causes local execution on `ai-master` instead of SSH to `sandbox-pi` (`192.168.1.99`). Fix: use standard YAML `all → children` structure.
- **Reserved port `8080` on `sandbox-pi`:** An existing `python3` service binds `0.0.0.0:8080`, causing `address already in use` errors for container port mappings. Always check `ss -tlnp` before assigning ports.
- **Pre-flight ping:** Always run `ansible -i <inventory> <group> -m ping` before executing new staging playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:22 PM EST.*
