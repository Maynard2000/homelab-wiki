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

The harvester reads `sources.txt`, which maps each source video URL to one or more `MM:SS-MM:SS` time ranges. It downloads only the specified segments (not full videos), then runs ffmpeg's silence detection to slice each segment into individual utterance-length clips. The result is a flat directory of short audio files ready for curation.

The `sources.txt` manifest is generated inline by the deploy playbook using base64-encoded URLs (decoded at deploy time) paired with hand-curated time ranges. Example entries from the playbook:

- **EP1** — multiple short ranges (e.g., `00:03:25-00:04:45`)
- **S2 Clip** — single range `00:00:00-00:02:15`
- **EP2** — one long range `00:01:30-00:08:30`
- **S1 Full** — five ranges spanning the full episode

### Curation Scripts (`orin-nano`)

The curation pipeline on `orin-nano` takes the raw sliced clips and performs quality filtering:

- **`curate_refs.py`** — the main curation script that isolates the Great Sage voice track, applies denoising, and normalizes audio levels for TTS training readiness.
- **`filter_pure_sage.py`** — a regex-based dialogue filter that identifies and retains only lines spoken by the Great Sage character, discarding other speakers.

### Inspection Playbook (Control Node)

The `inspect-tts-env.yml` playbook runs from the control node and uses `ansible.builtin.fetch` to pull `curate_refs.py` and `filter_pure_sage.py` from `orin-nano` into `/tmp/orin-tts-inspect/` on the control node. This allows review and diff-checking of the curation scripts without SSH-ing into `orin-nano` directly.

---

## 3. How It Is Deployed and Wired Together

### Deployment via Ansible

The entire pipeline is deployed through `homelab-iac/playbooks/deploy_raphael_harvester.yml`:

- **Target host:** `worker-01` (configurable via `target_worker` variable)
- **Privilege escalation:** `become: true` (runs as root)
- **User context:** Files are owned by `maynard` (or `ansible_user`)

**Deployment steps:**

1. Creates dataset staging directories (`/opt/raphael-tts/` and `/opt/raphael-tts/dataset/`) with `0755` permissions.
2. Generates `sources.txt` inline using a heredoc (`INNER_EOF`), writing URL-to-timerange mappings.
3. Deploys `harvest_dataset.py` — the incremental batch harvester and ffmpeg silence-slicer script.

### Data Flow

```
sources.txt (URL + time ranges)
        │
        ▼
harvest_dataset.py (worker-01)
  • Downloads segments via yt-dlp/ffmpeg
  • Silence-detects and slices into clips
        │
        ▼
/opt/raphael-tts/dataset/ (raw clips)
        │
        ▼  [transfer to orin-nano]
        │
curate_refs.py (orin-nano)
  • Voice isolation, denoise, normalize
        │
        ▼
filter_pure_sage.py (orin-nano)
  • Regex filter: Great Sage dialogue only
        │
        ▼
Training-ready audio → Piper TTS dataset
```

### Inspection & Review

The `inspect-tts-env.yml` playbook provides a pull-based review mechanism:

- **Host:** `orin-nano`
- **Fetched files:** `curate_refs.py`, `filter_pure_sage.py`
- **Destination:** `/tmp/orin-tts-inspect/` (flat, on control node)
- **Facts:** `gather_facts: false` (lightweight, no fact-gathering overhead)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|-----------|-----------|---------------------|
| TTS | Text-to-Speech | The end goal — Piper TTS model trained on curated Great Sage audio |
| STT | Speech-to-Text | Used in curation to verify transcript alignment of clips |
| IaC | Infrastructure as Code | The pipeline is fully declarative via Ansible playbooks in `homelab-iac` |
| ffmpeg | Free (formerly Fast) Media Manager | Core tool for downloading segments and silence-based slicing |
| MM:SS | Minutes:Seconds | Timestamp format used in `sources.txt` to define clip ranges |
| regex | Regular Expression | Pattern-matching used by `filter_pure_sage.py` to isolate Great Sage dialogue |
| b64 | Base64 Encoding | Source URLs are stored base64-encoded in the playbook for obfuscation |
| heredoc | Here-Document | Shell technique used inline in the playbook to generate `sources.txt` |
| fetch | Ansible Fetch Module | Pulls files from a remote host to the control node for inspection |
| OOM | Out of Memory | Relevant when processing long audio segments — slicing prevents memory pressure |

**Why this matters:** The pipeline demonstrates a complete IaC-driven ML data preparation workflow — from raw source material to training-ready dataset — with zero manual SSH steps. Every stage is reproducible, version-controlled, and inspectable from the control node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:56 PM EST.*
