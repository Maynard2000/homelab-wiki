# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Purpose |
|---------|------|---------|
| Harvester & Slicer | `pi4-worker-01` | Downloads source audio, slices into clips |
| Dataset directory | `pi4-worker-01` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | Isolation, denoising, normalization, STT |
| Inspection playbook | Control node | Fetches scripts from orin-nano for review |

**Key paths on `pi4-worker-01`:**

- `/opt/raphael-tts/` — root working directory (`raphael_dir`)
- `/opt/raphael-tts/dataset/` — staging area for raw audio clips (`dataset_dir`)
- `/opt/raphael-tts/scripts/harvest_dataset.py` — incremental batch harvester and ffmpeg silence-slicer script

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/` — curation workspace
- `/opt/raphael-tts-dataset/curate_refs.py` — full curation pipeline
- `/opt/raphael-tts-dataset/filter_pure_sage.py` — regex filter for Great Sage dialogue

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`pi4-worker-01`)

The `deploy_raphael_harvester.yml` playbook deploys a Python script (`harvest_dataset.py`) and supporting infrastructure to the Alpine-based Raspberry Pi worker. Its job:

- **Download** source audio from YouTube using base64-encoded URLs stored in playbook variables (decoded at runtime to avoid plaintext exposure in the repo).
- **Slice** the downloaded audio into individual clips using ffmpeg silence detection, guided by a `sources.txt` manifest that maps each source to specific timestamp ranges.
- **Stage** all resulting clips into the dataset directory for downstream curation.

The script (`harvest_dataset.py`) is a self-contained Python 3 program using `argparse`, `subprocess`, and `pathlib`. It reads the `sources.txt` manifest, invokes ffmpeg for each time-range slice, and writes output clips into the dataset directory.

### Source Manifest (`sources.txt`)

A heredoc-deployed manifest file maps four source identifiers to precise timestamp ranges:

- **EP1_URL** — multiple short segments (e.g., `00:03:25–00:04:45`, `00:09:40–00:11:45`)
- **S2_CLIP** — single continuous segment (`00:00:00–00:02:15`)
- **EP2_URL** — one long segment (`00:01:30–00:08:30`)
- **S1_FULL** — multiple segments spread across a long recording

Each line is pipe-delimited: `SOURCE_ID | range1,range2,...`. The file is owned by `raphael_user` and placed in the dataset directory.

### Curation Scripts (`orin-nano`)

Once raw clips are harvested, the curation pipeline on `orin-nano` handles:

- **Voice isolation** — separating the Great Sage voice from background audio
- **Denoising** — removing ambient noise
- **Normalization** — consistent loudness levels
- **Speech-to-text** — transcription for quality filtering
- **Regex filtering** (`filter_pure_sage.py`) — selecting only dialogue lines that match Great Sage speech patterns

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `deploy_raphael_harvester.yml`

| Setting | Value |
|---------|-------|
| Target host | `pi4-worker-01` (default) |
| Privilege escalation | `become: true` |
| User | `maynard` (default `ansible_user`) |
| Base directory | `/opt/raphael-tts` |
| Dataset directory | `/opt/raphael-tts/dataset` |

**Deployment tasks (in order):**

1. **Create staging directories** — `ansible.builtin.file` loop creates the dataset directory tree with `0755` permissions, owned by `raphael_user`.
2. **Deploy `sources.txt`** — heredoc writes the timestamp manifest into the dataset directory.
3. **Deploy `harvest_dataset.py`** — `ansible.builtin.copy` writes the Python script to `/opt/raphael-tts/scripts/` with mode `0755`.

### Source URL Variables

All YouTube source URLs are stored as base64-encoded strings in playbook vars:

- `ep1_url_b64`
- `raphael_s2_clip_b64`
- `ep2_url_b64`
- `s1_full_url_b64`

These are decoded at runtime by the harvester script, keeping actual URLs out of plaintext in the repository.

### Data Flow

1. **Ansible** pushes the harvester script and manifest to `pi4-worker-01`.
2. **`harvest_dataset.py`** downloads each YouTube source, slices it by the timestamp ranges in `sources.txt`, and writes clips to `/opt/raphael-tts/dataset/`.
3. **Raw clips** are transferred to `orin-nano` for curation (isolation → denoise → normalize → STT → regex filter).
4. **Curated clips** are ready for Piper TTS model training.

### Recent Repo Changes

Recent commits have focused on orchestrator improvements (4-zone KV cache architecture, thread lifecycle, context-aware tool gating), harness error-recovery caps (2 retries for consecutive tool parse/lint errors), and wiki guard enhancements (mobile table linter, centralized path/markdown linting). These changes support the broader Raphael infrastructure but do not alter the harvester pipeline's core deployment or data flow.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:09 PM EST.*
