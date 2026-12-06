# Raphael Homelab Knowledge Base (`wiki.home`)

> **Auto-Curated by Raphael (`agx-orin`)** · Last Updated: 2026-12-06 11:41 UTC · Mode: Continuous Low-Priority Learner

## Foundation & Architecture
*System overview, design principles, lessons learned, and the operational roadmap that ties everything together.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Homelab Goals & 3-Tier Architecture | [`architecture/01-overview`](/architecture/01-overview) | 2026-12-06 09:53 UTC |
| Triage, Tool Loop & Incremental RAG Pipeline | [`architecture/02-rag-and-triage`](/architecture/02-rag-and-triage) | 2026-12-06 09:56 UTC |
| Lessons Learned & Future Roadmap | [`docs/07-lessons-and-future-projects`](/docs/07-lessons-and-future-projects) | 2026-12-06 10:29 UTC |
| Operational Runbooks & Future Roadmap | [`runbooks/04-operations-and-roadmap`](/runbooks/04-operations-and-roadmap) | 2026-12-06 10:00 UTC |
| Service Bring-Up Standard Operating Procedure | [`docs/08-service-bringup-sop`](/docs/08-service-bringup-sop) | 2026-12-06 10:31 UTC |

## Hardware Nodes & Infrastructure
*Physical node profiles, networking, Ansible inventory, and hardware bring-up playbooks.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Node Deep-Dive: agx-orin | [`nodes/agx-orin`](/nodes/agx-orin) | 2026-12-06 10:18 UTC |
| Node Deep-Dive: maynard-Z170N-Gaming-5 | [`nodes/maynard-z170n-gaming-5`](/nodes/maynard-z170n-gaming-5) | 2026-12-06 10:20 UTC |
| Node Deep-Dive: orin-nano | [`nodes/orin-nano`](/nodes/orin-nano) | 2026-12-06 10:22 UTC |
| Pi 4 Worker Node | [`nodes/pi4-worker-01`](/nodes/pi4-worker-01) | 2026-12-06 11:07 UTC |
| Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale | [`services/caddy-and-tailscale`](/services/caddy-and-tailscale) | 2026-12-06 10:03 UTC |
| Infrastructure & Service Playbooks | [`playbooks/06-infrastructure-playbooks`](/playbooks/06-infrastructure-playbooks) | 2026-12-06 10:27 UTC |
| Hardware & Node Provisioning Playbooks | [`playbooks/10-hardware-node-playbooks`](/playbooks/10-hardware-node-playbooks) | 2026-12-06 11:23 UTC |
| Tier-0 Router & Appliance Playbooks | [`playbooks/13-tier0-router-playbooks`](/playbooks/13-tier0-router-playbooks) | 2026-12-06 11:35 UTC |

## AI Services & RAG Pipeline
*LLM inference, RAG server, Qdrant vector store, data curation, and the full retrieval-augmented generation pipeline.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: 3-Tier llama-server Inference Backends | [`services/llama-inference-servers`](/services/llama-inference-servers) | 2026-12-06 10:15 UTC |
| Raphael RAG Server | [`services/raphael-rag-server`](/services/raphael-rag-server) | 2026-12-06 11:05 UTC |
| Service Deep-Dive: Qdrant Vector DB & raphael-rag | [`services/qdrant-rag`](/services/qdrant-rag) | 2026-12-06 10:05 UTC |
| AI & Model Deployment Playbooks | [`playbooks/05-ai-deployment-playbooks`](/playbooks/05-ai-deployment-playbooks) | 2026-12-06 10:25 UTC |
| RAG Data Pipeline Playbooks | [`playbooks/11-rag-data-pipeline-playbooks`](/playbooks/11-rag-data-pipeline-playbooks) | 2026-12-06 11:25 UTC |
| Scout & Surgeon AST Code-Editing Workflow | [`docs/09-scout-and-surgeon-workflow`](/docs/09-scout-and-surgeon-workflow) | 2026-12-06 10:43 UTC |

## Voice & TTS Stack
*Speech-to-text, text-to-speech, voice model training, adapter servers, and voice migration workflows.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS) | [`services/voice-stt-tts`](/services/voice-stt-tts) | 2026-12-06 10:11 UTC |
| TTS Adapter Server | [`services/tts-adapter-server`](/services/tts-adapter-server) | 2026-12-06 11:21 UTC |
| Autonomous Voice Optimizer | [`services/autonomous-voice-optimizer`](/services/autonomous-voice-optimizer) | 2026-12-06 11:18 UTC |
| TTS Training & Voice Model Playbooks | [`playbooks/07-tts-training-playbooks`](/playbooks/07-tts-training-playbooks) | 2026-12-06 10:47 UTC |
| Voice & TTS Migration Playbooks | [`playbooks/12-voice-migration-playbooks`](/playbooks/12-voice-migration-playbooks) | 2026-12-06 11:41 UTC |

## Operations, Tools & Automation
*Ansible playbook catalog, wiki management, lab runner tools, migration runbooks, and day-2 operations.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Node Migration & Offload Playbooks | [`playbooks/08-migration-playbooks`](/playbooks/08-migration-playbooks) | 2026-12-06 10:50 UTC |
| Ansible Playbook Catalog | [`playbooks/09-ansible-playbook-catalog`](/playbooks/09-ansible-playbook-catalog) | 2026-12-06 11:01 UTC |
| OtterWiki Migration Runbook | [`docs/10-otterwiki-migration-runbook`](/docs/10-otterwiki-migration-runbook) | 2026-12-06 10:45 UTC |
| Service Deep-Dive: OtterWiki & AST Repo Mapper | [`services/otterwiki-and-mapper`](/services/otterwiki-and-mapper) | 2026-12-06 10:13 UTC |
| Raphael Mapper Service | [`services/raphael-mapper`](/services/raphael-mapper) | 2026-12-06 11:03 UTC |
| Raphael Tool Registry | [`tools/03-tool-registry`](/tools/03-tool-registry) | 2026-12-06 09:58 UTC |
| Cluster Health & Monitoring | [`services/cluster-health-monitoring`](/services/cluster-health-monitoring) | 2026-12-06 11:39 UTC |

## Homelab Knowledge Index

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Pi-hole DNS & Network Services | [`services/pihole-dns`](/services/pihole-dns) | 2026-12-06 11:37 UTC |
