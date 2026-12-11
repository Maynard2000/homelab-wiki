# Service Deep-Dive: 3-Tier llama-server Inference Backends

## Overview

The homelab runs a **three-tier LLM inference stack** built on `llama-server` (the HTTP server from llama.cpp). Each tier targets a different class of work — from instant triage to deep architectural reasoning — and is deployed on dedicated hardware via Ansible playbooks. A Python-based router (`router_triage.py`) classifies incoming prompts and escalates them to the appropriate backend.

---

## 1. What Is Installed & Configured

| Node | Hardware | Role |
|------|----------|------|
| `orin-nano` (`192.168.1.116`) | NVIDIA Jetson Orin Nano | Tier-0 Router |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K + GTX 1080 Ti | Tier-1 Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin (32 GB) | Tier-2 Deep Strategist |

### Service Endpoints

| Service | Host | Port |
|---------|------|------|
| Tier-0 Router (3B triage) | `orin-nano` (`192.168.1.116`) | `8085` |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | `8080` |
| Tier-2 Deep Strategist | `agx-orin` (`192.168.1.128`) | `8080` |
| Vision (on-demand) | `agx-orin` (`192.168.1.128`) | `8082` |
| STT (speech-to-text) | `orin-nano` (`192.168.1.116`) | `8001` |
| TTS (text-to-speech) | `orin-nano` (`192.168.1.116`) | `8880` |
| RAG service | `agx-orin` (`192.168.1.128`) | `8002` |
| Qdrant vector DB | `agx-orin` (`192.168.1.128`) | `6333` |
| Mapper | `orin-nano` (`192.168.1.116`) | `8003` |

All tiers expose an **OpenAI-compatible `/v1/chat/completions` API**, making them interchangeable from the client side.

### Loaded Models (detected)

- **Tier-0** (`orin-nano:8085`): `Qwen2.5-3B-Instruct-Q4_K_M.gguf`
- **Tier-1** (`maynard-Z170N-Gaming-5:8080`): `qwen2.5-coder-7b`
- **Tier-2** (`agx-orin:8080`): `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

## 2. What Each Service/Component Does in Plain English

### Tier-0 Router (3B Triage)
- **Role**: Classifies incoming prompts into three categories: CHAT, CODE, or STRATEGY.
- **Function**: Uses a simple rule-based system to determine the appropriate backend for each prompt. For example, prompts containing keywords like "architect" or "diagnose" are classified as STRATEGY.

### Tier-1 Fast Tactician
- **Role**: Handles quick, straightforward tasks that require coding or tool lookups.
- **Function**: Uses a smaller model (`qwen2.5-coder-7b`) to quickly process and respond to prompts that involve coding or simple tasks.

### Tier-2 Deep Strategist
- **Role**: Manages complex, multi-step reasoning and architectural planning.
- **Function**: Uses a larger model (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`) to handle intricate tasks that require deep understanding and strategic planning.

### Vision (on-demand)
- **Role**: Provides image recognition and analysis capabilities.
- **Function**: Uses a specialized model to process and analyze images, providing insights or performing tasks related to vision.

### STT (Speech-to-Text)
- **Role**: Converts spoken language into text.
- **Function**: Uses a speech recognition model to transcribe audio input into written text, enabling voice-based interactions.

### TTS (Text-to-Speech)
- **Role**: Converts text into spoken language.
- **Function**: Uses a text-to-speech engine to synthesize text into audio, enabling text-based interactions to be spoken aloud.

### RAG Service
- **Role**: Retrieves and augments information from a knowledge base.
- **Function**: Uses a Retrieval-Augmented Generation (RAG) model to search a knowledge base and generate responses that incorporate relevant information.

### Qdrant Vector DB
- **Role**: Stores and retrieves vector data for similarity search.
- **Function**: Uses a vector database to store embeddings of text or other data, enabling efficient similarity searches and retrieval of relevant information.

### Mapper
- **Role**: Maps and routes requests to the appropriate backend.
- **Function**: Uses a routing algorithm to determine which backend should handle a given request based on its complexity and type.

## 3. How It Is Deployed and Wired Together Under the Hood

### Ports
- **orin-nano**: 8085 (Router), 8001 (STT), 8880 (TTS), 8003 (Mapper)
- **maynard-Z170N-Gaming-5**: 8080 (Tier-1 Fast Tactician)
- **agx-orin**: 8080 (Tier-2 Deep Strategist), 8082 (Vision), 8002 (RAG), 6333 (Qdrant)

### Systemd Units
- **orin-nano**:
  - `router_triage.service`
  - `stt.service`
  - `tts.service`
  - `mapper.service`
- **maynard-Z170N-Gaming-5**:
  - `llama-server.service`
- **agx-orin**:
  - `llama-server.service`
  - `qdrant.service`
  - `raphael-rag.service`

### Playbooks
- **profile_infra.yaml**: Defines the inventory and roles for each node, including the services to be deployed and their ports.

### Data Flows
1. **Prompt Reception**: A user sends a prompt to the Tier-0 Router (`orin-nano` on port 8085).
2. **Classification**: The router classifies the prompt into CHAT, CODE, or STRATEGY.
3. **Routing**: The router routes the prompt to the appropriate backend:
   - **CHAT**: Sent to Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5` on port 8080).
   - **CODE**: Sent to Tier-2 Deep Strategist (`agx-orin` on port 8080).
   - **STRATEGY**: Sent to Tier-2 Deep Strategist (`agx-orin` on port 8080).
4. **Processing**: The backend processes the prompt using its respective model.
5. **Response**: The backend sends the response back to the router.
6. **Mapper**: The mapper routes the response back to the user.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **TLA**: Three-Letter Acronym
- **IaC**: Infrastructure as Code - Automates the deployment and management of infrastructure using code.
- **RAG**: Retrieval-Augmented Generation - Combines retrieval of relevant information from a knowledge base

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:30 AM EST.*
