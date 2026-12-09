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
- **Slice** long-form audio into short clips using ffmpeg silence detection, guided by a `sources.txt` manifest that maps each source to specific timestamp ranges.
- **Stage** all resulting clips into the dataset directory for downstream curation.

The script is deployed as an executable (`mode: "0755"`) owned by the `raphael_user` account (defaults to `maynard`).

### Source Manifest (`sources.txt`)

A heredoc-generated manifest file written to `{{ dataset_dir }}/sources.txt`. It maps four source identifiers to precise timestamp ranges:

- **EP1** — multiple short segments (e.g., `00:03:25–00:04:45`, `00:09:40–00:11:45`)
- **S2_CLIP** — single segment (`00:00:00–00:02:15`)
- **EP2** — one long segment (`00:01:30–00:08:30`)
- **S1_FULL** — five segments spread across a long recording

### Curation Scripts (`orin-nano`)

Once raw clips are harvested, the curation pipeline on `orin-nano` handles:

- **Voice isolation** — separating the Great Sage voice from background audio
- **Denoising and normalization** — cleaning and leveling audio for consistent TTS training
- **Speech-to-text transcription** — generating reference transcripts
- **Regex filtering** (`filter_pure_sage.py`) — keeping only dialogue lines attributable to the Great Sage character

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `deploy_raphael_harvester.yml`

| Setting | Value |
|---------|-------|
| Target host | `pi4-worker-01` (default) |
| Privilege escalation | `become: true` |
| User | `maynard` (via `raphael_user`) |
| Base directory | `/opt/raphael-tts` |
| Dataset directory | `/opt/raphael-tts/dataset` |

**Deployment tasks (in order):**

1. **Create staging directories** — `ansible.builtin.file` loop ensures the dataset tree exists with correct ownership and `0755` permissions.
2. **Write `sources.txt`** — a heredoc block populates the manifest with source URLs and timestamp ranges, owned by `raphael_user`.
3. **Deploy `harvest_dataset.py`** — `ansible.builtin.copy` writes the Python script inline, sets it executable, and assigns ownership.

### Source URL Variables (Base64-Encoded)

Four YouTube sources are referenced via base64-encoded variables to keep plaintext URLs out of the repository:

- `ep1_url_b64`
- `raphael_s2_clip_b64`
- `ep2_url_b64`
- `s1_full_url_b64`

These are decoded at runtime inside the harvester script or manifest generation step.

### Data Flow Summary

1. **Ansible** pushes the harvester script and source manifest to `pi4-worker-01`.
2. **`harvest_dataset.py`** downloads audio via ffmpeg, slices by timestamp ranges from `sources.txt`, and writes clips to `/opt/raphael-tts/dataset/`.
3. **Clips are transferred** to `orin-nano` for curation (isolation, denoising, STT, filtering).
4. **Curated clips** are ready for Piper TTS model training.

### Recent Changes

Recent commits have focused on orchestrator improvements (4-zone KV cache architecture, thread lifecycle, context-aware tool gating) and harness reliability (capping consecutive tool parse/lint errors at 2 retries). The wiki guard now enforces a max 4-column mobile table linter and centralizes path/markdown linting with defensive JSON/Markdown parsing and error recovery. The discovered node inventory state was also updated.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:24 PM EST.*
