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
- Copies application files from `files/raphael-mapper/` to the install directory.
- Installs a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file or unit changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech synthesis server tuned for the "Raphael" voice character. The playbook:

- Sets the system clock to a fixed date for reproducibility.
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Uses `espeak-ng` for IPA phonemization.
  - Runs ONNX inference via `onnxruntime` with the `en_US-amy-medium` Piper model.
  - Applies custom DSP: +4% pitch lift, 11ms harmonic shimmer (18% wet mix).
  - Uses tuned synthesis scales: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.
  - Outputs raw PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for liveness checks.

**Key detail:** This playbook uses `gather_facts: false` and a `raw` module with a heredoc to push the entire server script in one shot—no separate file copy required.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Dataset root** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node using `ansible.builtin.fetch`. Useful for reviewing or modifying TTS training data pipelines without SSH-ing into the node.

---

### 4. `deploy-orin-llm.yml` — LLM Server on Orin

Referenced in the repository for compiling and deploying `llama-server` on Orin-class hardware via CMake. This playbook handles the build-and-deploy cycle for local LLM inference.

---

## Service Bring-Up SOP

Per the standard operating procedure (`wiki.home/runbooks/service-bringup-sop.md`):

1. **Select target node** (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** using systemd or OpenRC.
5. **Verify** service status and logs.
6. **Post-deploy hygiene:** Git commit changes, update wiki.

---

## Known Pitfalls & Lessons

- **Sandbox port conflict:** On `sandbox-pi` (`192.168.1.99`), port `8080` is already bound by a `python3` service—avoid using it for container port mappings.
- **Inventory syntax:** Always use the standard YAML `all → children` structure with SSH; avoid `ansible_connection: local` at play level.
- **Pre-flight check:** Always ping the target before running staging playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:28 PM EST.*
