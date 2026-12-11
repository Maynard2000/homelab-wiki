# Tier-0 Router & Appliance Playbooks

## Overview

The Tier-0 layer is the fast-triage and edge-compute stratum of the homelab. It comprises two distinct deployments: a **lightweight Alpine appliance node** (Raspberry Pi 4) handling baseline network and system duties, and a **Tier-0 router LLM** running on the Orin Nano that provides sub-second intent classification before requests escalate to heavier models. A companion migration playbook (`migrate-tier0-to-orin-nano.yml`) consolidates sensory, voice, and RAG sidecars onto the Orin Nano's NVMe storage, decommissioning them from the AGX Orin.

---

## 1. What Is Installed & Configured

### Node Inventory

| Node | Role |
|------|------|
| `appliance` (`192.168.1.167`) | Alpine edge appliance (Pi 4) |
| `orin-nano` | Tier-0 router LLM + sidecars |

### Appliance Node (Raspberry Pi 4)

- **Hardware:** Raspberry Pi 4 Model B Rev 1.5, 4 cores @ 1.5 GHz
- **OS:** Alpine Linux (`apk`, OpenRC init)
- **User:** `maynard` (passwordless sudo)
- **NIC:** `eth0` up at 1000 Mb/s (`bcmgenet` driver)

**Installed packages:** `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`.

**Enabled OpenRC services:** `sshd`, `acpid`, `syslog`.

### Tier-0 Router (Orin Nano)

- **Model:** Qwen2.5-3B-Instruct Q4_K_M (GGUF)
- **Inference engine:** `llama-server` (precompiled ARM64 SM87 binaries)
- **Port:** `8085`
- **Context window:** 8192 tokens
- **GPU offload:** All layers (`--n-gpu-layers 99`)
- **Systemd unit:** `raphael-router.service`

### Tier-0 Sidecars (Orin Nano — migrated from AGX Orin)

| Service | Port | Function |
|---------|------|----------|
| `raphael-stt` | `8001` | Speech-to-text (faster-whisper `small.en`, int8) |
| `raphael-tts` | `8880` | Text-to-speech (Kokoro-82M ONNX) |
| `qdrant` | `6333` | Vector database for RAG retrieval |
| `raphael-rag` | `8002` | RAG API server (retrieval-augmented generation) |

---

## 2. What Each Service Does in Plain English

### Appliance Node

The Raspberry Pi 4 acts as a **network utility box**. It runs `dnsmasq` for lightweight DNS/DHCP, `iptables` for firewall rules, and standard SSH access for management. It is intentionally minimal—no GPU, no LLM—just reliable edge networking.

### Tier-0 Router LLM (`raphael-router`)

This is the **front-door classifier**. When a user or system sends a request, the router model (Qwen2.5-3B) reads the prompt and decides which Tier-1 or Tier-2 node should handle it. It runs entirely in GPU memory on the Orin Nano's Ampere GPU, achieving sub-second latency. The 8192-token context window is enough to classify complex multi-line requests without bottlenecking.

### STT Sidecar (`raphael-stt`)

Converts spoken audio into text using **faster-whisper** (a CTranslate2-optimized Whisper implementation). The `small.en` model at int8 quantization runs fast on the Orin Nano. A custom homelab vocabulary prompt ensures technical terms like "SeaweedFS," "Proxmox," and "Tailscale" are transcribed correctly rather than phonetically mangled.

### TTS Sidecar (`raphael-tts`)

Generates speech from text using **Kokoro-82M**, an ONNX-exported neural TTS model. A custom DSP configuration (`raphael_dsp.json`) applies pitch lifting, pre-emphasis, and multi-tap reverb to produce a distinctive "Great Sage" voice character with measured MSE loss of 0.201.

### Qdrant (`qdrant`)

A purpose-built **vector similarity database**. It stores embeddings of documents, code chunks, and knowledge-base articles. When Raphael needs context to answer a question, it queries Qdrant for the most semantically relevant passages.

### RAG API (`raphael-rag`)

The **retrieval-augmented generation** server that sits between Qdrant and the LLMs. It accepts a query, retrieves relevant chunks from Qdrant, assembles a context window, and passes it to the inference layer. This grounds LLM responses in actual homelab documentation rather than hallucination.

---

## 3. How It Is Deployed & Wired Together

### Deployment Playbooks

| Playbook | Target | Purpose |
|----------|--------|---------|
| `appliance.yml` | `appliance` | Baseline Alpine config |
| `deploy_tier0_router.yml` | `orin-nano` | Router LLM setup |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Sidecar migration |

### Router Deployment Flow

1. **Binary staging:** `deploy_tier0_router.yml` first archives `/opt/llama.cpp/build/bin` from `agx-orin` (which has the ARM64 SM87 build), fetches it to the control plane (`ai-master`), then pushes it to `orin-nano`.
2. **Model download:** The playbook pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/`.
3. **Systemd unit:** A `raphael-router.service` unit is written to `/etc/systemd/system/`, configured to run `llama-server` with `--host 0.0.0.0 --port 8085 --ctx-size 8192 --n-gpu-layers 99`. It restarts on failure with a 5-second backoff.

### Sidecar Migration Flow

The `migrate-tier0-to-orin-nano.yml` playbook:

1. Installs system audio dependencies (`ffmpeg`, `libsndfile1`) and Python tooling.
2. Creates the directory tree under `/opt/raphael-multimodal/` (STT, TTS) and `/opt/raphael-rag/` (Qdrant storage, cache).
3. Builds an isolated Python venv at `/opt/raphael-multimodal/venv` with `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `FastAPI`, and `uvicorn`.
4. Copies the pre-staged Kokoro-82M ONNX model and voice bundle from `ai-master`.
5. Writes the STT server script with the homelab vocabulary prompt baked in.
6. Writes the TTS DSP parameters for the Great Sage voice.

### Data Flow Summary

```
User Audio → STT (8001) → Text → Router (8085) → Intent Classification
                                                      ↓
                                              Tier-1 or Tier-2 LLM
                                                      ↓
                                              RAG API (8002) ← Qdrant (6333)
                                                      ↓
                                              Response Text → TTS (8880) → Audio
```

All sidecars bind to `0.0.0.0` on the Orin Nano, making them reachable from other nodes on the LAN. The router is the single entry point—clients never call Tier-1/Tier-2 directly; the router decides routing based on prompt complexity and task

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:48 PM EST.*
