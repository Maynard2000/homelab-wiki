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

The source URLs are decoded from base64 at runtime and point to specific YouTube videos containing Great Sage dialogue episodes. The playbook targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true` for root-level access, and stores everything under `/opt/raphael-tts/` owned by the `maynard` user.

### Curation Script (`curate_refs.py`)

Deployed to `orin-nano` via Ansible's `copy` module (mode `0755`, owned by `maynard`), this script runs the full curation pipeline:

1. **Vocal stem isolation** – separates the voice from background music/effects
2. **Denoising** – removes residual noise artifacts
3. **32 kHz normalization** – standardizes sample rate and amplitude for TTS consistency
4. **STT transcription** – runs speech-to-text to produce reference transcripts

The playbook (`curate-raphael-refs.yml`) executes the script using the curator virtual environment (`{{ curator_venv }}/bin/python3`) with `become: false` (no root needed), then displays the top 5 curated Great Sage reference clips via a debug task.

### Content Filter (`filter_pure_sage.py`)

This script acts as a quality gate between raw harvested audio and the final training set. It uses two regex patterns:

- **`SAGE_START_RE`** – matches lines beginning with Great Sage's characteristic speech patterns (e.g., "notice", "confirmed", "understood", "warning", "affirmative", "unique skill", "acquisition", "announcement"). These are the formal, system-like utterances the TTS model should learn.
- **`RIMURU_NOISE_RE`** – matches casual/human speech patterns (e.g., "gonna", "wanna", "dude", "slime", "awesome", "heck") that indicate Rimuru's narration or non-Great-Sage dialogue. Clips matching these are excluded.

The script operates across three directories on `orin-nano`:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input – unfiltered harvested clips |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Intermediate – post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Output – clips confirmed as Great Sage dialogue |

It uses `numpy`, `wave`, and `subprocess` for audio processing and transcription, and `shutil` for file management.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook targeting `orin-nano` that fetches `curate_refs.py` and `filter_pure_sage.py` to the control node at `/tmp/orin-tts-inspect/` for offline review. It uses `ansible.builtin.fetch` with `flat: true` and `gather_facts: false` for speed.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                    │
│                                                                     │
│  deploy_raphael_harvester.yml ──► pi4-worker-01 (Alpine)           │
│  curate-raphael-refs.yml ──────► orin-nano                         │
│  inspect-tts-env.yml ──────────► orin-nano (fetch only)            │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow (End-to-End)

1. **Harvest** – `deploy_raphael_harvester.yml` pushes the harvester script to `pi4-worker-01`. The script decodes base64 YouTube URLs, downloads audio, and silence-slices it into clips stored in `/opt/raphael-tts/dataset/`.

2. **Transfer** – Raw clips are moved to `orin-nano` at `/opt/raphael-tts-dataset/raw/` (manual or scripted transfer between hosts).

3. **Curation** – `curate-raphael-refs.yml` deploys `curate_refs.py` to `orin-nano` and executes it. The script isolates vocals, denoises, normalizes to 32 kHz, and transcribes each clip.

4. **Filtering** – `filter_pure_sage.py` reads from `raw/`, applies regex matching against transcriptions, and sorts clips into `isolated/` and `pure_sage/` based on whether they match Great Sage speech patterns or contain Rimuru noise.

5. **Inspection** – `inspect-tts-env.yml` pulls the latest scripts back to the control node for review and version control.

### Key Configuration Details

| Setting | Value | Notes |
|---------|-------|-------|
| Target worker | `pi4-worker-01` | Default; overridable via `target_worker` var |
| Harvester user | `maynard` | Via `ansible_user` or `raphael_user` fallback |
| Harvester directory | `/opt/raphael-tts/` | Root-owned deployment (`become: true`) |
| Curation host | `orin-nano` | No root required (`become: false`) |
| Curation root | `/opt/raphael-tts-dataset/` | Owned by `maynard` |
| Script permissions | `0755` | Executable by owner and group |
| Source URLs | 4 episodes/clips | Base64-encoded in playbook vars |
| Audio target | 32 kHz | Normalization target for Piper compatibility |

### Ansible Playbook Inventory

| Playbook | Module Used | Host | Privilege |
|----------|-------------|------|-----------|
| `deploy_raphael_harvester.yml` | `copy`, `command` | `pi4-worker-01` | `become: true` |
| `curate-raphael-refs.yml` | `copy`, `command`, `debug` | `orin-nano` | `become: false` |
| `inspect-tts-env.yml` | `fetch` | `orin-nano` | None (read-only) |

The pipeline is entirely file-driven—no systemd units, network ports, or persistent services are involved. Each stage runs as a one-shot batch process triggered by Ansible, making it idempotent and easy to re-run as new source material becomes available.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:20 UTC.*
