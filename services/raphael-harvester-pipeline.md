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

The source URLs are stored as base64-encoded variables in the Ansible playbook (`ep1_url_b64`, `ep2_url_b64`, `s1_full_url_b64`, `raphael_s2_clip_b64`) and decoded at deploy time into `sources.txt`. Each line pairs a URL with a comma-separated list of time ranges, for example:

```
${EP1_URL} | 00:03:25-00:04:45,00:05:24-00:05:50,00:09:40-00:11:45
```

The playbook creates the staging directories, writes `sources.txt`, and deploys `harvest_dataset.py` in a single run.

### Curation Scripts (`orin-nano`)

Once raw clips exist, the curation pipeline on `orin-nano` handles quality control:

- **`curate_refs.py`** — the full curation pipeline: audio isolation, denoising, loudness normalization, and speech-to-text transcription to label each clip.
- **`filter_pure_sage.py`** — a regex-based filter that scans transcriptions and keeps only clips where the Great Sage character is speaking, discarding narration or other characters.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook runs from the control node and uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` locally. This lets you review and diff the curation scripts without SSH-ing into the node.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

1. **Ansible playbook** `deploy_raphael_harvester.yml` targets `worker-01` (configurable via `target_worker` variable, defaults to `worker-01`).
2. It runs with `become: true` (root privileges) under the `maynard` user context.
3. Tasks execute in order:
   - Create `/opt/raphael-tts/` and `/opt/raphael-tts/dataset/` with `0755` permissions owned by `maynard`.
   - Write `sources.txt` using a heredoc (`INNER_EOF`) with decoded base64 URLs and hardcoded time ranges.
   - Deploy `harvest_dataset.py` into `/opt/raphael-tts/scripts/`.

### Data Flow

```
sources.txt (URLs + time ranges)
        │
        ▼
  harvest_dataset.py  ──►  raw audio clips in dataset/
        │
        ▼
  [transfer to orin-nano]
        │
        ▼
  curate_refs.py  ──►  isolated, denoised, normalized clips
        │
        ▼
  filter_pure_sage.py  ──►  Great Sage-only clips (final dataset)
```

### Inspection & Review

The `inspect-tts-env.yml` playbook provides a one-command fetch:

```yaml
- hosts: orin-nano
  tasks:
    - ansible.builtin.fetch:
        src: "{{ dataset_root }}/{{ item }}"
        dest: "/tmp/orin-tts-inspect/"
        flat: true
      loop:
        - "curate_refs.py"
        - "filter_pure_sage.py"
```

This keeps the control node in sync with whatever curation logic is running on `orin-nano` without manual copying.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|-------------------|
| **TTS** | Text-to-Speech | The end goal — training a Piper TTS voice model for the Great Sage character |
| **STT** | Speech-to-Text | Used in curation to transcribe clips so `filter_pure_sage.py` can identify dialogue |
| **IaC** | Infrastructure as Code | The entire pipeline is deployed via Ansible playbooks in `homelab-iac`, not manual setup |
| **ffmpeg** | Fast Forward Moving Picture Experts Group | The audio/video processing tool used for silence detection and clip slicing |
| **URL** | Uniform Resource Locator | Source video addresses stored as base64-encoded variables in the playbook |
| **YAML** | Yet Another Markup Language | The format of all Ansible playbooks and configuration files |
| **SSH** | Secure Shell | Protocol used by `ansible.builtin.fetch` to pull files from `orin-nano` |
| **API** | Application Programming Interface | The interface `harvest_dataset.py` uses to download video segments |
| **regex** | Regular Expression | Pattern-matching syntax used in `filter_pure_sage.py` to identify Great Sage dialogue |
| **heredoc** | Here Document | Bash technique used in the playbook to write multi-line `sources.txt` content |
| **base64** | Base-64 Encoding | Encoding scheme used to store source URLs in the playbook (avoids special-character issues) |
| **MM:SS** | Minutes:Seconds | Timestamp format used in `sources.txt` to define exact clip boundaries within source videos |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:35 AM EST.*
