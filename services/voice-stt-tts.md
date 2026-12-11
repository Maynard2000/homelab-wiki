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
  - 3-tap reverb (8.0 / 15.5 / 24.0 ms) with gains 0.315 / 0.2163 / 0.1275
  - Stereo width: 6.8 ms
  - MSE loss target: 0.20101

### Neural Voice Conversion — `raphael-rvc` on `z170n:8890`

- **Model:** Custom RVC v2 (`great_sage_en.pth` + `.index`, IVF298, 40 kHz, 400 epochs trained on 68 verified Mallorie Rodak English dub clips).
- **Runtime:** CUDA GPU (`cuda:0`, `is_half=True`), co-resident with `llama-server.service` at ~10,485 / 11,264 MiB VRAM.

### Nightly Voice Optimizer — `raphael-tts-nightly-train` on `orin-nano`

- **Systemd unit:** `raphael-tts-nightly-train.service` (Type=oneshot), triggered daily at **03:00** via `raphael-tts-nightly-train.timer`.
- **Script:** `autonomous_voice_optimizer.py` at `/opt/raphael-tts-dataset/train_sage/`.
- **Capabilities:** Can start/stop/restart `gpt-sovits-backend` and `raphael-tts` via passwordless sudoers rule (`/etc/sudoers.d/raphael-tts-train`).

---

## 3. How It's Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|---|---|---|
| `deploy-orin-multimodal.yml` | `agx-orin` | Original STT+TTS+Vision sidecar deploy |
| `deploy-orin-kokoro.yml` | `agx-orin` | Kokoro-82M TTS with DSP |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Current Tier-0 STT/TTS/RAG deploy |
| `nightly-tts-train.yml` | `orin-nano` | Nightly GPT-SoVITS optimizer |
| `migrate-raphael-voice.yml` | `thinkpad-p53` → `agx-orin` | Export fine-tuned ONNX, retire legacy |

### Data Flow (Voice Pipeline)

1. **Input audio** arrives at `orin-nano:8001` → Whisper transcribes to text.
2. **LLM generates response** (via router or direct inference).
3. **Opener playback:** First sentence fetched from `/static/openers/` (0 ms latency), followed by 380 ms cadence pause.
4. **Body synthesis:** First 2 declarative sentences (≤260 chars) sent to `orin-nano:8880` (Kokoro) in parallel while opener plays.
5. **Hop 2 — Voice conversion:** Kokoro output forwarded to `z170n:8890` (RVC) for neural voice morphing to the Great Sage persona.

### Key Ports

- **8001** — STT (faster-whisper, OpenAI-compatible)
- **8880** — TTS (Kokoro-82M + DSP)
- **8890** — RVC voice conversion (z170n)

### Configuration in `config.py`

```python
STT_URL = f"http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions"
TTS_URL = f"http://{ORIN_NANO_HOST}:8880/v1/audio/speech"
```

Both resolve to `192.168.1.116` by default. The lab-runner imports these URLs for all voice interactions.

### Systemd Units Summary

- `raphael-tts.service` — Kokoro TTS server on orin-nano
- `raphael-rvc.service` — RVC conversion on z170n
- `raphael-tts-nightly-train.service` — oneshot voice optimizer (03:00 daily)
- `gpt-sovits-backend` — GPT-SoVITS training backend (managed by optimizer)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts voice input to text for the LLM pipeline |
| **TTS** | Text-to-Speech | Synthesises spoken responses from LLM output |
| **RVC** | Retrieval-based Voice Conversion | Morphs generic TTS output into the Great Sage persona voice |
| **ONNX** | Open Neural Network Exchange | Portable model format enabling GPU/CPU inference without framework dependencies |
| **DSP** | Digital Signal Processing | Post-processing (pitch, reverb, emphasis) applied to raw TTS output |
| **MSE** | Mean Squared Error | Loss metric used to fit DSP parameters optimally |
| **VRAM** | Video RAM | GPU memory; RVC and llama-server share ~10.5 GiB on z17

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:10 PM EST.*
