# Raphael Homelab Knowledge Base (`wiki.home`)

> **Auto-Curated by Raphael (`agx-orin`)** · Last Updated: 2026-12-06 10:59 UTC · Mode: Continuous Low-Priority Learner

## Foundation & Architecture
*Core system overview, RAG pipeline design, tool registry, and operational roadmap — start here to understand the big picture.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Homelab Goals & 3-Tier Architecture | [`architecture/01-overview`](/architecture/01-overview) | 2026-12-06 09:53 UTC |
| Triage, Tool Loop & Incremental RAG Pipeline | [`architecture/02-rag-and-triage`](/architecture/02-rag-and-triage) | 2026-12-06 09:56 UTC |
| Raphael Tool Registry | [`tools/03-tool-registry`](/tools/03-tool-registry) | 2026-12-06 09:58 UTC |
| Operational Runbooks & Future Roadmap | [`runbooks/04-operations-and-roadmap`](/runbooks/04-operations-and-roadmap) | 2026-12-06 10:00 UTC |

## Hardware & Node Management
*Physical and virtual nodes, hardware specs, and per-node configuration for every machine in the cluster.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Node Deep-Dive: agx-orin | [`nodes/agx-orin`](/nodes/agx-orin) | 2026-12-06 10:18 UTC |
| Node Deep-Dive: orin-nano | [`nodes/orin-nano`](/nodes/orin-nano) | 2026-12-06 10:22 UTC |
| Node Deep-Dive: maynard-Z170N-Gaming-5 | [`nodes/maynard-z170n-gaming-5`](/nodes/maynard-z170n-gaming-5) | 2026-12-06 10:20 UTC |
| Pi 4 Worker Node | [`nodes/pi4-worker-01`](/nodes/pi4-worker-01) | 2026-12-06 10:52 UTC |

## Services & Networking
*Running services — inference servers, RAG, voice, wiki, networking, and custom Raphael services.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale | [`services/caddy-and-tailscale`](/services/caddy-and-tailscale) | 2026-12-06 10:03 UTC |
| Service Deep-Dive: Qdrant Vector DB & raphael-rag | [`services/qdrant-rag`](/services/qdrant-rag) | 2026-12-06 10:05 UTC |
| Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS) | [`services/voice-stt-tts`](/services/voice-stt-tts) | 2026-12-06 10:11 UTC |
| Service Deep-Dive: OtterWiki & AST Repo Mapper | [`services/otterwiki-and-mapper`](/services/otterwiki-and-mapper) | 2026-12-06 10:13 UTC |
| Service Deep-Dive: 3-Tier llama-server Inference Backends | [`services/llama-inference-servers`](/services/llama-inference-servers) | 2026-12-06 10:15 UTC |
| Raphael Mapper Service | [`services/raphael-mapper`](/services/raphael-mapper) | 2026-12-06 10:57 UTC |
| Raphael RAG Server | [`services/raphael-rag-server`](/services/raphael-rag-server) | 2026-12-06 10:59 UTC |

## Playbooks & Automation
*Ansible playbooks, deployment procedures, infrastructure automation, TTS training, and migration workflows.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| AI & Model Deployment Playbooks | [`playbooks/05-ai-deployment-playbooks`](/playbooks/05-ai-deployment-playbooks) | 2026-12-06 10:25 UTC |
| Infrastructure & Service Playbooks | [`playbooks/06-infrastructure-playbooks`](/playbooks/06-infrastructure-playbooks) | 2026-12-06 10:27 UTC |
| TTS Training & Voice Model Playbooks | [`playbooks/07-tts-training-playbooks`](/playbooks/07-tts-training-playbooks) | 2026-12-06 10:47 UTC |
| Node Migration & Offload Playbooks | [`playbooks/08-migration-playbooks`](/playbooks/08-migration-playbooks) | 2026-12-06 10:50 UTC |
| Ansible Playbook Catalog | [`playbooks/09-ansible-playbook-catalog`](/playbooks/09-ansible-playbook-catalog) | 2026-12-06 10:54 UTC |

## Operational Docs & Workflows
*Lessons learned, service bring-up SOPs, scout-and-surgeon workflow, and migration runbooks for day-to-day operations.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Lessons Learned & Future Roadmap | [`docs/07-lessons-and-future-projects`](/docs/07-lessons-and-future-projects) | 2026-12-06 10:29 UTC |
| Service Bring-Up Standard Operating Procedure | [`docs/08-service-bringup-sop`](/docs/08-service-bringup-sop) | 2026-12-06 10:31 UTC |
| Scout & Surgeon AST Code-Editing Workflow | [`docs/09-scout-and-surgeon-workflow`](/docs/09-scout-and-surgeon-workflow) | 2026-12-06 10:43 UTC |
| OtterWiki Migration Runbook | [`docs/10-otterwiki-migration-runbook`](/docs/10-otterwiki-migration-runbook) | 2026-12-06 10:45 UTC |
