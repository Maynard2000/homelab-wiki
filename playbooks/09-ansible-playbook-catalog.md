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
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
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

**What it does:** Deploys a custom text-to-speech server on the Pi 4 worker. The playbook:

- Writes a self-contained Python server (`/opt/piper/server.py`) that uses `espeak-ng` for IPA phonemization and ONNX Runtime for neural waveform generation.
- Applies custom DSP tuning: +4% pitch lift, 11 ms harmonic shimmer (18% wet mix), and tuned scales (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`) for a crisp, youthful tone.
- Exposes a `/health` endpoint for liveness checks.
- Outputs 16-bit mono PCM WAV at the model's native sample rate.

**Key dependencies:** `onnxruntime`, `numpy`, `espeak-ng`, Piper voice model files.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that fetches two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` to the control node for local review. Uses `ansible.builtin.fetch` with `flat: true` to pull files without directory structure.

---

### 4. `deploy-orin-llm.yml` — LLM Server on Orin

Referenced in the repository for compiling and deploying `llama-server` on Orin-class hardware via CMake. Full task details are maintained in the playbook file itself.

---

## Service Bring-Up SOP

Per the canonical runbook (`wiki.home/runbooks/service-bringup-sop.md`), deploying any new service follows this sequence:

1. **Select target node** — choose from the fleet (`orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** — create `/opt/<service>` on the target.
3. **Deploy via Ansible** — run `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable** — ensure systemd (or OpenRC) unit is active.
5. **Verify** — health check, review logs, rollback if needed.
6. **Post-deploy hygiene** — commit to `homelab-iac`, update wiki.

---

## Known Pitfalls & Lessons

- **Sandbox inventory syntax:** Always use standard YAML `all → children` structure. Avoid play-level list syntax with `ansible_connection: local` to prevent accidental local execution.
- **Reserved port `8080` on `sandbox-pi` (`192.168.1.99`):** A `python3` service already binds `0.0.0.0:8080`. Container port mappings to `8080` will fail with `address already in use`.
- **Pre-flight ping:** Always run `ansible -i <inventory> <group> -m ping` before executing new staging playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:09 AM EST.*
