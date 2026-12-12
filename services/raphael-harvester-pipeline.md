# Raphael Harvester Pipeline – Data Collection and Curation Flow

## Overview

The Raphael Harvester Pipeline is an automated, multi-stage system for collecting, slicing, curating, and preparing audio samples of the "Great Sage" character voice for use as training data in a Piper TTS model. The pipeline spans two primary hosts in the homelab and is orchestrated entirely through Ansible playbooks stored in the `homelab-iac` repository.

---

## 1. What Is Installed and Configured

| Component | Host | Purpose |
|---------|------|---------|
| Harvester & Slicer | `worker-01` | Downloads source audio, slices into clips |
| Dataset directory | `worker-01` | Stores harvested raw audio clips |
| Curation scripts | `orin-nano` | Isolation, denoising, normalization, STT |
| Inspection playbook | Control node | Fetches scripts from orin-nano for review |

**Key paths on `worker-01`:**

- `/opt/raphael-tts/` — root working directory (`raphael_dir`)
- `/opt/raphael-tts/dataset/` — staging area for raw audio clips (`dataset_dir`)
- `/opt/raphael-tts/dataset/sources.txt` — manifest of source URLs and MM:SS time ranges
- `/opt/raphael-tts/scripts/harvest_dataset.py` — incremental batch harvester and ffmpeg silence-slicer script

**Key paths on `orin-nano`:**

- `/opt/raphael-tts-dataset/` — curation workspace (`dataset_root`)
- `/opt/raphael-tts-dataset/curate_refs.py` — full curation pipeline (deployed from `files/curate_refs.py`)
- `/opt/raphael-tts-dataset/filter_pure_sage.py` — regex filter for Great Sage dialogue

---

## 2. What Each Service Does (Plain English)

### Harvester & Slicer (`worker-01`)

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence-detection filter to slice each segment into individual utterance-length clips. This produces a clean set of short audio files ready for curation.

The source URLs are stored as base64-encoded variables in the Ansible playbook (`ep1_url_b64`, `ep2_url_b64`, `s1_full_url_b64`, `raphael_s2_clip_b64`) and decoded at deploy time into `sources.txt`. Each entry pairs a URL with a comma-separated list of time ranges, for example:

```
${EP1_URL} | 00:03:25-00:04:45,00:05:24-00:05:50,00:09:40-00:11:45
${S2_CLIP} | 00:00:00-00:02:15
${EP2_URL} | 00:01:30-00:08:30
${S1_FULL} | 00:50:00-00:56:00,02:02:00-02:10:00,...
```

### Curation Scripts (`orin-nano`)

Once raw clips land on `worker-01`, the curation stage runs on `orin-nano`:

- **`curate_refs.py`** — the full curation pipeline: isolates the voice track, applies denoising, normalizes loudness, and runs STT (speech-to-text) to generate transcripts for each clip.
- **`filter_pure_sage.py`** — a regex-based filter that scans transcripts and keeps only clips where the Great Sage character is speaking, discarding narration, other characters, or off-topic audio.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` on the control node. This lets the operator review and version-control the curation scripts without SSH-ing into the Orin Nano directly.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **Playbook execution:** The operator runs `deploy_raphael_harvester.yml` from the control node, targeting `worker-01` (configurable via `target_worker` variable, defaults to `worker-01`).
2. **Directory creation:** Ansible creates `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` with mode `0755`, owned by the `raphael_user` (defaults to `ansible_user` or `maynard`).
3. **Manifest generation:** A heredoc task writes `sources.txt` with all decoded URLs and their time ranges, then sets ownership.
4. **Script deployment:** The `harvest_dataset.py` script is pushed to `/opt/raphael-tts/scripts/` on the worker.

### Data Flow

```
sources.txt (URLs + time ranges)
        │
        ▼
  harvest_dataset.py  ──►  raw audio clips in dataset_dir/
        (worker-01)
        │
        ▼  [manual or scheduled transfer]
  curate_refs.py  ──►  denoised, normalized, transcribed clips
        (orin-nano)
        │
        ▼
  filter_pure_sage.py  ──►  Great Sage-only clips ready for Piper TTS training
```

### Key Variables

| Variable | Default | Role |
|----------|---------|------|
| `target_worker` | `worker-01` | Which node runs the harvester |
| `raphael_user` | `maynard` | File ownership on worker |
| `raphael_dir` | `/opt/raphael-tts` | Root working directory |
| `dataset_dir` | `/opt/raphael-tts/dataset` | Clip staging area |
| `dataset_root` | `/opt/raphael-tts-dataset` | Curation workspace on orin-nano |

### Inspection Playbook Details

The `inspect-tts-env.yml` playbook targets `orin-nano` with `gather_facts: false` (no fact-gathering overhead). It loops over two filenames and uses `ansible.builtin.fetch` with `flat: true` to copy them directly into `/tmp/orin-tts-inspect/` without recreating the directory structure.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **TTS** | Text-to-Speech | The end goal: training a Piper TTS voice model using curated Great Sage audio clips |
| **STT** | Speech-to-Text | Used in curation to transcribe clips so `filter_pure_sage.py` can identify Great Sage dialogue |
| **IaC** | Infrastructure as Code | The entire pipeline is defined in Ansible playbooks in `homelab-iac`, making deployment reproducible |
| **ffmpeg** | Free (formerly "Fast") MPEG File Encoder | The audio processing tool that detects silence and slices long segments into individual clips |
| **MM:SS** | Minutes:Seconds | The timestamp format used in `sources.txt` to mark start/end of each audio segment to harvest |
| **Heredoc** | Here-Doc (document) | A shell/Ansible technique for writing multi-line file content inline within a task |
| **Base64** | Base-64 Encoding | Source URLs are stored base64-encoded in playbook variables to avoid plaintext URLs in version control |
| **Regex** | Regular Expression | Pattern-matching syntax used by `filter_pure_sage.py` to identify Great Sage speech patterns in transcripts |
| **Denoising** | — | Removing background noise from audio clips to improve

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:48 PM EST.*
