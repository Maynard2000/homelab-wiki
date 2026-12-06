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

**Source URLs configured** (base64-decoded):

| Variable | Decoded URL |
|----------|-------------|
| `ep1_url_b64` | `youtube.com/watch?v=aNJeqk_J6xY` |
| `raphael_s2_clip_b64` | `youtube.com/watch?v=UQCAR5IYYqs=` |
| `ep2_url_b64` | `youtube.com/watch?v=kjgpvdc20Ow=` |
| `s1_full_url_b64` | `youtube.com/watch?v=O5PERIDGduY=` |

### Curation Pipeline (`curate-raphael-refs.yml`)

This playbook runs on `orin-nano` and performs the heavy-lift audio processing:

1. **Deploys** `curate_refs.py` to `{{ dataset_root }}/curate_refs.py` (owned by `maynard`, mode `0755`)
2. **Executes** the script via the curator virtual environment (`{{ curator_venv }}/bin/python3`)
3. **Displays** the top 5 curated Great Sage reference clips from stdout

The script performs vocal stem isolation, denoising, 32 kHz normalization, and speech-to-text transcription in a single pass.

### Content Filter (`filter_pure_sage.py`)

This script acts as a quality gate, separating clips that contain authentic Great Sage dialogue from those contaminated by other characters (particularly Rimuru). It uses two regex patterns:

- **`SAGE_START_RE`** — Matches lines beginning with Great Sage's characteristic speech patterns: *"notice"*, *"answer"*, *"confirmed"*, *"understood"*, *"report"*, *"warning"*, *"affirmative"*, *"negative"*, *"unique skill"*, *"extra skill"*, *"attained"*, *"creating"*, *"deletion of data"*, *"receiving thought"*, *"judging from"*, *"signs of life"*, *"the magic of"*, *"the energy has"*, *"it appears"*, and others.

- **`RIMURU_NOISE_RE`** — Rejects clips containing casual/human speech markers: *"i'm"*, *"gonna"*, *"wanna"*, *"dude"*, *"yeah"*, *"slime"*, *"baldi"*, *"p-ha"*, *"shabam"*, and similar informal expressions.

The script operates across three directories on `orin-nano`:

| Directory | Path | Role |
|-----------|------|------|
| Raw | `/opt/raphael-tts-dataset/raw` | Input clips from harvester |
| Isolated | `/opt/raphael-tts-dataset/isolated` | Post vocal-isolation clips |
| Pure Sage | `/opt/raphael-tts-dataset/pure_sage` | Final filtered clips passing both regex gates |

It uses `numpy`, `wave`, and `subprocess` for audio analysis and transcription.

### Inspection Playbook (`inspect-tts-env.yml`)

A lightweight diagnostic playbook that runs from the control node against `orin-nano`. It fetches `curate_refs.py` and `filter_pure_sage.py` to `/tmp/orin-tts-inspect/` for offline review without modifying the target host.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  Control Node (homelab-iac repo)                                │
│                                                                 │
│  1. deploy_raphael_harvester.yml  ──▶  pi4-worker-01           │
│  2. curate-raphael-refs.yml       ──▶  orin-nano               │
│  3. inspect-tts-env.yml           ──▶  orin-nano (read-only)   │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow

```
YouTube Sources
       │
       ▼ (base64-decoded URLs)
┌──────────────────┐
│  pi4-worker-01   │  Downloads + silence-slices
│  /opt/raphael-tts│  (--noise-db -26, --min-silence 0.30,
│  /dataset/       │   --min-len 1.8, --max-len 11.0)
└──────────────────┘
       │
       ▼ (raw audio clips transferred)
┌──────────────────┐
│  orin-nano       │  Vocal isolation → denoise → 32kHz
│  /opt/raphael-   │  normalization → STT transcription
│  tts-dataset/    │
│  raw/            │
│  isolated/       │
│  pure_sage/      │
└──────────────────┘
       │
       ▼ (regex filtering)
┌──────────────────┐
│  pure_sage/      │  Final Great Sage clips ready for
│  (curated refs)  │  Piper TTS training
└──────────────────┘
```

### Key Configuration Details

| Aspect | Detail |
|--------|--------|
| Privilege escalation | Harvester runs `become: true`; curation runs `become: false` (user-space) |
| User context | `maynard` on both hosts |
| Python execution | Curation uses dedicated venv at `{{ curator_venv }}` |
| File permissions | Scripts deployed at mode `0755`, owned by `maynard:maynard` |
| Target override | Harvester target set via `target_worker` var (defaults to `pi4-worker-01`) |
| Source management | URLs stored as base64 in playbook vars, parsed at runtime from `SOURCES_FILE` |

### Orchestration Notes

- The pipeline is **sequential**: harvest first on the Pi, then curate on the Orin Nano (which has more compute for ML-based isolation and STT).
- The inspection playbook provides a **non-destructive audit path** — it pulls scripts to the control node without altering `orin-nano`.
- The `filter_pure_sage.py` script integrates `subprocess` calls (likely to an STT engine) and `numpy` for waveform analysis, making it dependent on the same venv as `curate_refs.py`.
- All deployment is **idempotent** via Ansible's `copy` and `command` modules; re-running playbooks refreshes scripts and re-executes curation without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:37 UTC.*
