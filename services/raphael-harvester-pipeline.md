# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, isolating, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS (text-to-speech) model. The pipeline spans multiple hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Path | Purpose |
|-----------|------|------|---------|
| Harvester & Slicer | `pi4-worker-01` (Alpine) | `/opt/raphael-tts/` | Downloads source audio and slices it into silence-delimited clips |
| Dataset directory | `pi4-worker-01` | `/opt/raphael-tts/dataset/` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | `/opt/raphael-tts-dataset/` | Vocal isolation, denoising, normalization, transcription |
| `curate_refs.py` | `orin-nano` | `/opt/raphael-tts-dataset/curate_refs.py` | Full curation pipeline (isolation → denoise → normalize → STT) |
| `filter_pure_sage.py` | `orin-nano` | `/opt/raphael-tts-dataset/filter_pure_sage.py` | Regex-based content filter to isolate Great Sage dialogue |
| Curator venv | `orin-nano` | `{{ curator_venv }}` | Python virtual environment with audio/ML dependencies |
| Inspection playbook | Control node | `homelab-iac/inspect-tts-env.yml` | Fetches scripts from orin-nano for review |

---

## 2. What Each Service/Component Does

### Harvester & Slicer (`deploy_raphael_harvester.yml`)

This playbook deploys a batch audio harvester to the Alpine-based Raspberry Pi 4 worker. It:

- **Downloads** source audio from YouTube URLs (stored as base64-encoded strings in playbook variables)
- **Silence-slices** the downloaded audio into individual clips suitable for TTS training
- Configures slicing parameters via CLI arguments:
  - `--noise-db` (default `-26.0`): Threshold in dB for detecting silence vs. speech
  - `--min-silence` (default `0.30`): Minimum silence duration in seconds to trigger a cut
  - `--min-len` (default `1.8`): Minimum clip length in seconds (discards shorter fragments)
  - `--max-len` (default `11.0`): Maximum clip length in seconds (splits longer segments)

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes. The playbook targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true`, and uses the `maynard` user by default.

**Source URLs (base64-decoded):**

| Variable | YouTube Video ID |
|----------|-----------------|
| `ep1_url_b64` | `aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `UQCAR5IYYqs=` |
| `ep2_url_b64` | `kjgpvdc20Ow=` |
| `s1_full_url_b64` | `O5PERIDGduY=` |

The harvester script reads from a sources file (`SOURCES_FILE`), parses URLs, and processes each one through the download-and-slice workflow.

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the quality-control stage:

1. **Deploys** `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` with mode `0755`, owned by `maynard`
2. **Executes** the script via the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Displays** the top 5 curated Great Sage reference clips from stdout

The curation script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in sequence.

### Content Filter (`filter_pure_sage.py`)

This script acts as a quality gate, separating clips that contain authentic Great Sage dialogue from those contaminated by other characters (particularly Rimuru). It uses two regex patterns:

- **`SAGE_START_RE`** — Matches lines beginning with Great Sage's characteristic speech patterns: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"negative"*, *"unique skill"*, *"extra skill"*, *"attained"*, *"creating"*, *"deletion of data"*, *"receiving thought"*, *"judging from"*, *"signs of life"*, *"the magic of"*, *"the energy has"*, *"it appears"*, and others.

- **`RIMURU_NOISE_RE`** — Rejects clips containing casual/colloquial language associated with other characters: *"i'm"*, *"gonna"*, *"wanna"*, *"dude"*, *"yeah"*, *"slime"*, *"awesome"*, *"freaking"*, and similar informal expressions.

The script operates across three directories on `orin-nano`:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final filtered output |

It uses `numpy`, `wave`, and `subprocess` for audio analysis and transcription.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that targets `orin-nano`, fetches `curate_refs.py` and `filter_pure_sage.py` from `/opt/raphael-tts-dataset/` to `/tmp/orin-tts-inspect/` on the control node, and makes them available for manual review without modifying the remote host.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──► pi4-worker-01                │
│  curate-raphael-refs.yml ──────► orin-nano                     │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)        │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow (End-to-End)

1. **Harvest** — `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01:/opt/raphael-tts/`. The script downloads YouTube audio (URLs decoded from base64 variables), then silence-slices it using configurable dB thresholds and duration bounds. Output lands in `/opt/raphael-tts/dataset/`.

2. **Transfer** — Raw clips move from `pi4-worker-01` to `orin-nano:/opt/raphael-tts-dataset/raw` (manual or scripted copy between hosts).

3. **Curate** — `curate-raphael-refs.yml` deploys and executes `curate_refs.py` on `orin-nano`. This performs vocal stem isolation (separating the Great Sage voice from background music/other speakers), denoising, normalization to 32 kHz, and STT transcription. Results are stored in `/opt/raphael-tts-dataset/isolated/`.

4. **Filter** — `filter_pure_sage.py` applies regex matching against transcriptions. Clips matching `SAGE_START_RE` and not matching `RIMURU_NOISE_RE` are promoted to `/opt/raphael-tts-dataset/pure_sage/`.

5. **Inspect** — `inspect-tts-env.yml` pulls the curation scripts back to the control node for code review or debugging.

### Key Configuration Details

| Setting | Value | Context |
|---------|-------|---------|
| Harvester host | `pi4-worker-01` (Alpine) | Default target, overridable via `target_worker` |
| Curation host | `orin-nano` | Runs ML/audio workloads |
| Privilege escalation | `become: true` (harvester), `become: false` (curation) | Harvester needs root for `/opt/`; curation runs as `maynard` |
| Audio sample rate | 32 kHz | Normalization target in curation pipeline |
| Silence threshold | −26.0 dB | Harvester slicing parameter |
| Clip length bounds | 1.8 s – 11.0 s | Harvester slicing parameter |
| Minimum silence gap | 0.30 s | Harvester slicing parameter |
| File ownership | `maynard:maynard` | Both harvester and curation scripts |
| Script permissions | `0755` | Executable by owner and group |

### Orchestration Notes

- All playbooks live in `homelab-iac/playbooks/` and are invoked manually or via scheduled runs from the control node.
- The pipeline is **not** a continuous service — it runs as discrete Ansible playbook executions triggered on demand.
- No systemd units or network ports are involved; the pipeline is entirely file-based and script-driven.
- The base64 encoding of YouTube URLs in playbook variables keeps source references out of plain-text logs while remaining easily decodable at runtime.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:50 UTC.*
