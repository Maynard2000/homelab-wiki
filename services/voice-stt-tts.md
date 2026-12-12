# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## 1. What Is Installed & Configured

The homelab runs a **multi-hop voice pipeline** that converts spoken input to text (STT) and synthesises spoken responses (TTS) across two edge nodes, with a nightly training loop for voice quality.

| Node | Role | Key Services |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | Tier-0 sensory hub | STT (8001), Kokoro TTS (8880), GPT-SoVITS training |
| `z170n` (`192.168.1.103`) | GPU inference node | RVC voice conversion (8890), llama-server (8080) |

**Legacy nodes retired:** `thinkpad-p53` and `worker-01` previously hosted standalone Piper TTS instances (`raphael-tts.service`). Both are now stopped and disabled via `migrate-raphael-voice.yml`.

---

## 2. What Each Component Does

### Speech-to-Text — `raphael-stt` on `orin-nano:8001`

- **Engine:** `faster-whisper` running the `small.en` model at `int8` precision.
- **Endpoint:** `POST /v1/audio/transcriptions` (OpenAI-compatible).
- **Homelab vocabulary prompt:** A hardcoded `HOMELAB_PROMPT` biases Whisper toward correct transcription of terms like *SeaweedFS*, *Qdrant*, *Proxmox*, *Tailscale*, etc.
- **Health check:** `GET /health` returns `{"status": "ok", "node": "orin-nano", "model": "small.en"}`.
- **Runtime:** Python venv at `/opt/raphael-multimodal/venv`, served via FastAPI + Uvicorn.

### Text-to-Speech — `raphael-tts` on `orin-nano:8880`

- **Engine:** Kokoro-82M ONNX (`kokoro-v1.0.onnx` + `voices-v1.0.bin`).
- **Voice:** `af_aoede` at `speed=0.94`.
- **Output:** 24 kHz mono WAV (~1.7 s synthesis latency).
- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible).
- **Custom DSP layer:** A `raphael_dsp.json` applies mathematically fitted post-processing:
  - Pitch lift: 1.08
  - Pre-emphasis: 0.085
  - 3-tap comb filter (8.0 / 15.5 / 24.0 ms, gains 0.315 / 0.2163 / 0.1275)
  - Stereo widening: 6.8 ms
  - Fitted MSE loss: 0.20101

### Neural Voice Conversion — `raphael-rvc` on `z170n:8890`

- **Model:** Custom RVC v2 (`great_sage_en.pth` + `great_sage_en.index`).
- **Training data:** 68 verified Mallorie Rodak English dub clips, 400 epochs, IVF298 index at 40 kHz.
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`), co-resident with `llama-server` at ~10,485 / 11,264 MiB VRAM (~0.4% headroom).

### Nightly Voice Optimizer — `raphael-tts-nightly-train` on `orin-nano`

- **Systemd unit:** `raphael-tts-nightly-train.service` (Type=oneshot), triggered daily at **03:00** via `raphael-tts-nightly-train.timer`.
- **Script:** `autonomous_voice_optimizer.py` in `/opt/raphael-tts-dataset/train_sage/`.
- **GPT-SoVITS backend:** Managed via `gpt-sovits-backend.service`; the optimizer has passwordless sudo to start/stop/restart both `gpt-sovits-backend` and `raphael-tts`.
- **CUDA libs:** `LD_LIBRARY_PATH` includes cuDSS, cuSPARSELt, CUDA 12.6, and CUPTI paths for aarch64.

---

## 3. How It Is Deployed & Wired Together

### Ansible Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | STT + TTS + vision sidecars |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Full Tier-0 stack |
| `nightly-tts-train.yml` | `orin-nano` | GPT-SoVITS nightly timer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX, retire legacy |

### Data Flow (Voice Pipeline)

1. **Input:** Audio captured → sent to `orin-nano:8001` (`STT_URL` in `config.py`).
2. **Hop 0 — Opener playback:** Pre-recorded openers served from `/static/openers/` at 0 ms, followed by a 380 ms cadence pause. Spoken body capped to first 2 declarative sentences (≤260 chars), fetched in parallel.
3. **Hop 1 — Base prosody:** Text → Kokoro-82M on `orin-nano:8880` (`TTS_URL` in `config.py`) → 24 kHz WAV.
4. **Hop 2 — Voice conversion:** WAV → RVC on `z170n:8890` → final Great Sage persona voice.

### Key Ports

- **8001** — STT (faster-whisper)
- **8880** — TTS (Kokoro-82M + DSP)
- **8890** — RVC voice conversion
- **6333** — Qdrant (co-located on `orin-nano` for RAG)

### Systemd Units

- `raphael-stt.service` — FastAPI/Uvicorn STT server
- `raphael-tts.service` — Kokoro TTS server
- `raphael-rvc.service` — RVC conversion on `z170n`
- `raphael-tts-nightly-train.service` + `.timer` — 03:00 daily voice optimizer

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts voice input to text for LLM processing |
| **TTS** | Text-to-Speech | Synthesises spoken responses from LLM output |
| **RVC** | Retrieval-based Voice Conversion | Applies persona voice transfer post-synthesis |
| **ONNX** | Open Neural Network Exchange | Portable model format for CPU/GPU inference |
| **DSP** | Digital Signal Processing | Post-processing (pitch, reverb) to shape voice character |
| **MSE** | Mean Squared Error | Loss metric used to fit DSP parameters |
| **VRAM** | Video RAM | GPU memory; RVC + llama-server nearly saturate z170n |
| **WAV** | Waveform Audio File | Output container format (24 kHz mono) |
| **KV-cache** | Key-Value Cache | GPU memory used by llama

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:24 AM EST.*
