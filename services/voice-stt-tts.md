# Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS)

## Overview

The homelab's voice pipeline gives Raphael the ability to **hear** (STT) and **speak** (TTS). Both capabilities run as FastAPI sidecar services on the Orin Nano (`192.168.1.116`), with a downstream neural voice conversion hop on the z170n (`192.168.1.103`). The services expose OpenAI-compatible endpoints so the rest of the stack can call them with standard client libraries.

---

## 1. What Is Installed & Configured

| Component | Engine | Host (`IP`) | Port |
|---|---|---|---|
| **STT** | faster-whisper (`small.en`, int8) | `orin-nano` (`192.168.1.116`) | 8001 |
| **TTS (primary)** | Kokoro-82M ONNX + fitted DSP | `orin-nano` (`192.168.1.116`) | 8880 |
| **RVC (voice conv.)** | RVC v2 `great_sage_en` | `z170n` (`192.168.1.103`) | 8890 |
| **Voice training** | GPT-SoVITS autonomous optimizer | `orin-nano` (`192.168.1.116`) | — |

All services live under `/opt/raphael-multimodal/` with a shared Python venv at `/opt/raphael-multimodal/venv`.

---

## 2. What Each Service Does in Plain English

### Speech-to-Text (STT) — Port 8001

The STT sidecar accepts an audio file upload and returns a transcription. It uses **faster-whisper** running the `small.en` model at int8 precision, which balances accuracy and speed on Jetson hardware. A **homelab vocabulary prompt** is baked in so domain-specific terms (SeaweedFS, Proxmox, Tailscale, etc.) are recognized correctly rather than misheard.

- **Endpoint:** `POST /v1/audio/transcriptions` (OpenAI-compatible)
- **Health:** `GET /health` → `{"status": "ok", "node": "orin-nano", "model": "small.en"}`
- **Config reference:** `STT_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8001/v1/audio/transcriptions`

### Text-to-Speech (TTS) — Port 8880

The TTS service converts text into speech using the Kokoro-82M ONNX model and a fitted DSP. It supports a wide range of voices and can be easily extended with additional models.

- **Endpoint:** `POST /v1/audio/speech` (OpenAI-compatible)
- **Health:** `GET /health` → `{"status": "ok", "node": "orin-nano", "model": "Kokoro-82M ONNX"}`
- **Config reference:** `TTS_URL` in `config.py` points to `http://{ORIN_NANO_HOST}:8880/v1/audio/speech`

### RVC (Voice Conversion) — Port 8890

The RVC service converts the voice from the TTS service into a different voice using the RVC v2 model. This allows for voice customization and can be used to match the voice of a specific person.

- **Endpoint:** `POST /v1/audio/convert` (OpenAI-compatible)
- **Health:** `GET /health` → `{"status": "ok", "node": "z170n", "model": "RVC v2 great_sage_en"}`
- **Config reference:** `RVC_URL` in `config.py` points to `http://{Z170N_HOST}:8890/v1/audio/convert`

### Voice Training

The voice training service uses GPT-SoVITS to optimize the voice models. It automatically adjusts the models to better match the voice of the user, improving the quality of the TTS output.

- **Endpoint:** `POST /v1/voice/train` (Custom)
- **Health:** `GET /health` → `{"status": "ok", "node": "orin-nano", "model": "GPT-SoVITS"}`
- **Config reference:** Not applicable, as this service is run as a background process

---

## 3. How It Is Deployed and Wired Together Under the Hood

### Deployment

The services are deployed using Ansible playbooks. The `deploy-orin-multimodal.yml` playbook deploys the STT and TTS services on the Orin Nano, while the `deploy-orin-rag.yml` playbook deploys the RVC service on the z170n. The `deploy_raphael_tts_alpine.yml` and `deploy_raphael_tts_ubuntu.yml` playbooks deploy the TTS server and pipeline on worker nodes.

### Configuration

The configuration for each service is stored in the `config.py` file. The `STT_URL`, `TTS_URL`, and `RVC_URL` variables are used to specify the endpoints for each service. The `ORIN_NANO_HOST` and `Z170N_HOST` variables are used to specify the IP addresses of the Orin Nano and z170n, respectively.

### Data Flows

The data flows through the system as follows:

1. The user uploads an audio file to the STT service.
2. The STT service transcribes the audio file and returns the transcription.
3. The transcription is sent to the TTS service, which converts it into speech.
4. The speech is sent to the RVC service, which converts the voice into a different voice.
5. The final audio output is sent back to the user.

### Systemd Units

The services are managed using systemd units. The `raphael-tts.service` unit file is used to start and stop the TTS service, while the `raphael-rvc.service` unit file is used to start and stop the RVC service.

### Playbooks

The deployment is automated using Ansible playbooks. The `deploy-orin-multimodal.yml` playbook installs the necessary dependencies and creates the directory structure for the STT and TTS services. The `deploy-orin-rag.yml` playbook installs the necessary dependencies and creates the directory structure for the RVC service. The `deploy_raphael_tts_alpine.yml` and `deploy_raphael_tts_ubuntu.yml` playbooks install the necessary dependencies and create the directory structure for the TTS server and pipeline.

### Ports

The services use the following ports:

- STT: 8001
- TTS: 8880
- RVC: 8890

### Summary

The homelab's voice pipeline consists of three main services: STT, TTS, and RVC. The STT service transcribes audio files, the TTS service converts text into speech, and the RVC

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:24 AM EST.*
