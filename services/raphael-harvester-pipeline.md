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

### Source URLs (Base64-Encoded)

The harvester playbook stores YouTube URLs as base64-encoded strings in its variables, decoded at runtime:

| Variable | Decoded Target |
|----------|---------------|
| `ep1_url_b64` | `youtube.com/watch?v=aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `youtube.com/watch?v=UQCAR5IYYqs=` |
| `ep2_url_b64` | `youtube.com/watch?v=kjgpvdc20Ow=` |
| `s1_full_url_b64` | `youtube.com/watch?v=O5PERIDGduY=` |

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
- Accepts a `--sources` argument pointing to a file of URLs (`SOURCES_FILE` default)
- Targets `pi4-worker-01` by default (overridable via `target_worker`), runs with `become: true` under the `maynard` user

### Curation Pipeline (`curate-raphael-refs.yml`)

Deployed to `orin-nano`, this playbook:

1. **Copies** `curate_refs.py` from the `homelab-iac/files/` directory to `{{ dataset_root }}/curate_refs.py` with mode `0755`, owned by `maynard`
2. **Executes** the script via the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Runs** vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in a single pass
4. **Displays** the top 5 curated Great Sage reference clips from stdout for immediate operator review

### Content Filter (`filter_pure_sage.py`)

A Python script that applies regex-based filtering to separate "pure Great Sage" dialogue from other character speech (notably Rimuru). It operates across three directories:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input: all harvested clips |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Intermediate: vocal-isolated stems |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Output: filtered Great Sage-only clips |

**Inclusion regex** (`SAGE_START_RE`): Matches transcripts beginning with Great Sage system phrases — `notice`, `answer`, `confirmed`, `understood`, `report`, `warning`, `affirmative`, `negative`, `request confirmed`, `acquisition`, `analysis`, `announcement`, `unique skill`, `extra skill`, `attained`, `creating`, `deletion of data`, `receiving thought`, `judging from`, `signs of life`, `the magic of`, `the energy has`, `it appears`.

**Exclusion regex** (`RIMURU_NOISE_RE`): Rejects clips containing casual/human speech markers — `i'm`, `gonna`, `wanna`, `dude`, `yeah`, `slime`, `awesome`, `freaking`, and similar informal language that indicates Rimuru's internal monologue rather than Great Sage's formal announcements.

The script uses `numpy`, `wave`, and `subprocess` for audio processing and transcription.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook targeting `orin-nano` that fetches `curate_refs.py` and `filter_pure_sage.py` to `/tmp/orin-tts-inspect/` on the control node using `ansible.builtin.fetch`. This allows the operator to review the current state of curation scripts without SSH-ing into the worker.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  deploy_raphael_harvester.yml ──► pi4-worker-01 (Alpine)       │
│  curate-raphael-refs.yml ──────► orin-nano                     │
│  inspect-tts-env.yml ──────────► orin-nano (fetch scripts)     │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow (End-to-End)

1. **Harvest** (`pi4-worker-01`): The harvester downloads YouTube audio, silence-slices it using the configured dB threshold and duration bounds, and writes clips to `/opt/raphael-tts/dataset/`.

2. **Transfer** (manual or scripted): Raw clips are moved to `orin-nano` at `/opt/raphael-tts-dataset/raw/`.

3. **Curation** (`orin-nano`): `curate_refs.py` runs the full pipeline — vocal stem isolation separates the voice track, denoising cleans artifacts, normalization resamples to 32 kHz, and STT produces text transcripts.

4. **Filtering** (`orin-nano`): `filter_pure_sage.py` reads transcripts, applies the inclusion/exclusion regex pair, and moves qualifying clips to `/opt/raphael-tts-dataset/pure_sage/`.

5. **Review**: The `curate-raphael-refs.yml` playbook prints the top 5 curated references to stdout. The `inspect-tts-env.yml` playbook pulls scripts to the control node for code review.

### Key Configuration Details

| Setting | Value | Context |
|---------|-------|---------|
| Harvester user | `maynard` (via `ansible_user`) | Both hosts |
| Harvester directory | `/opt/raphael-tts` | `pi4-worker-01` |
| Dataset root (curation) | `/opt/raphael-tts-dataset` | `orin-nano` |
| Script permissions | `0755` | Deployed via `ansible.builtin.copy` |
| Execution user | `maynard` (non-root, `become: false`) | Curation scripts |
| Audio target sample rate | 32 kHz | Normalization step |
| Silence threshold | −26.0 dB | Harvester slicing |
| Min clip length | 1.8 s | Harvester slicing |
| Max clip length | 11.0 s | Harvester slicing |

### Ansible Playbook Relationships

- `deploy_raphael_harvester.yml` is self-contained — it deploys and runs the harvester on the Pi 4.
- `curate-raphael-refs.yml` assumes the curator venv already exists on `orin-nano` and that raw audio is present in the dataset root.
- `inspect-tts-env.yml` is purely diagnostic — it has no side effects on the target host beyond reading files.

All playbooks live in `homelab-iac/playbooks/` and reference shared files from `homelab-iac/files/`. The pipeline is idempotent in deployment (copy tasks overwrite cleanly) but the harvester and curator scripts themselves are batch-oriented and not designed for repeated incremental runs without manual cleanup.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:38 AM EST.*
