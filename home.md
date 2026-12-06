# Raphael Homelab Knowledge Base (`wiki.home`)

> **Auto-Curated by Raphael (`agx-orin`)** · Last Updated: 2026-12-06 12:52 UTC · Mode: Continuous Low-Priority Learner

## Foundation & Architecture
*System overview, design principles, tooling registry, and operational roadmap. Start here to understand the homelab-iac ecosystem.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Homelab Goals & 3-Tier Architecture | [`architecture/01-overview`](/architecture/01-overview) | 2026-12-06 12:22 UTC |
| Triage, Tool Loop & Incremental RAG Pipeline | [`architecture/02-rag-and-triage`](/architecture/02-rag-and-triage) | 2026-12-06 12:25 UTC |
| Raphael Tool Registry | [`tools/03-tool-registry`](/tools/03-tool-registry) | 2026-12-06 12:27 UTC |
| Operational Runbooks & Future Roadmap | [`runbooks/04-operations-and-roadmap`](/runbooks/04-operations-and-roadmap) | 2026-12-06 12:29 UTC |
| Lessons Learned & Future Roadmap | [`docs/07-lessons-and-future-projects`](/docs/07-lessons-and-future-projects) | 2026-12-06 10:29 UTC |
| Service Bring-Up Standard Operating Procedure | [`docs/08-service-bringup-sop`](/docs/08-service-bringup-sop) | 2026-12-06 10:31 UTC |
| Scout & Surgeon AST Code-Editing Workflow | [`docs/09-scout-and-surgeon-workflow`](/docs/09-scout-and-surgeon-workflow) | 2026-12-06 10:43 UTC |

## Hardware Nodes
*Physical and virtual node documentation covering every machine in the cluster, from Jetson units to Pi workers.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Node Deep-Dive: agx-orin | [`nodes/agx-orin`](/nodes/agx-orin) | 2026-12-06 12:43 UTC |
| Node Deep-Dive: maynard-Z170N-Gaming-5 | [`nodes/maynard-z170n-gaming-5`](/nodes/maynard-z170n-gaming-5) | 2026-12-06 12:46 UTC |
| Node Deep-Dive: orin-nano | [`nodes/orin-nano`](/nodes/orin-nano) | 2026-12-06 12:48 UTC |
| Pi 4 Worker Node | [`nodes/pi4-worker-01`](/nodes/pi4-worker-01) | 2026-12-06 11:07 UTC |
| Pi-hole Node | [`nodes/pihole-node`](/nodes/pihole-node) | 2026-12-06 12:01 UTC |
| Hardware & Node Provisioning Playbooks | [`playbooks/10-hardware-node-playbooks`](/playbooks/10-hardware-node-playbooks) | 2026-12-06 11:23 UTC |

## Core Services
*All running services: RAG stack, inference servers, voice/TTS, DNS, networking, monitoring, and the Raphael subsystems.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Raphael RAG Server | [`services/raphael-rag-server`](/services/raphael-rag-server) | 2026-12-06 11:05 UTC |
| Raphael Mapper Service | [`services/raphael-mapper`](/services/raphael-mapper) | 2026-12-06 11:03 UTC |
| Raphael Harvester Service | [`services/raphael-harvester`](/services/raphael-harvester) | 2026-12-06 11:59 UTC |
| Raphael Train – Fine-Tuning Orchestrator | [`services/raphael-train`](/services/raphael-train) | 2026-12-06 12:13 UTC |
| Raphael Voice Pipeline – End-to-End Voice Orchestration | [`services/raphael-voice-pipeline`](/services/raphael-voice-pipeline) | 2026-12-06 12:15 UTC |
| Service Deep-Dive: Qdrant Vector DB & raphael-rag | [`services/qdrant-rag`](/services/qdrant-rag) | 2026-12-06 12:34 UTC |
| Service Deep-Dive: 3-Tier llama-server Inference Backends | [`services/llama-inference-servers`](/services/llama-inference-servers) | 2026-12-06 12:41 UTC |
| Service Deep-Dive: Speech-to-Text (STT) & Text-to-Speech (TTS) | [`services/voice-stt-tts`](/services/voice-stt-tts) | 2026-12-06 12:37 UTC |
| TTS Adapter Server | [`services/tts-adapter-server`](/services/tts-adapter-server) | 2026-12-06 11:21 UTC |
| Autonomous Voice Optimizer | [`services/autonomous-voice-optimizer`](/services/autonomous-voice-optimizer) | 2026-12-06 11:18 UTC |
| Service Deep-Dive: Pi-hole DNS, Caddy, autossh & Tailscale | [`services/caddy-and-tailscale`](/services/caddy-and-tailscale) | 2026-12-06 12:32 UTC |
| Pi-hole DNS & Network Services | [`services/pihole-dns`](/services/pihole-dns) | 2026-12-06 11:37 UTC |
| Service Deep-Dive: OtterWiki & AST Repo Mapper | [`services/otterwiki-and-mapper`](/services/otterwiki-and-mapper) | 2026-12-06 12:39 UTC |
| Cluster Health & Monitoring | [`services/cluster-health-monitoring`](/services/cluster-health-monitoring) | 2026-12-06 11:39 UTC |

## Playbooks & Automation
*Ansible playbooks, deployment procedures, migration guides, and infrastructure automation references.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| AI & Model Deployment Playbooks | [`playbooks/05-ai-deployment-playbooks`](/playbooks/05-ai-deployment-playbooks) | 2026-12-06 12:50 UTC |
| Infrastructure & Service Playbooks | [`playbooks/06-infrastructure-playbooks`](/playbooks/06-infrastructure-playbooks) | 2026-12-06 12:52 UTC |
| TTS Training & Voice Model Playbooks | [`playbooks/07-tts-training-playbooks`](/playbooks/07-tts-training-playbooks) | 2026-12-06 10:47 UTC |
| Node Migration & Offload Playbooks | [`playbooks/08-migration-playbooks`](/playbooks/08-migration-playbooks) | 2026-12-06 10:50 UTC |
| Ansible Playbook Catalog | [`playbooks/09-ansible-playbook-catalog`](/playbooks/09-ansible-playbook-catalog) | 2026-12-06 11:01 UTC |
| RAG Data Pipeline Playbooks | [`playbooks/11-rag-data-pipeline-playbooks`](/playbooks/11-rag-data-pipeline-playbooks) | 2026-12-06 11:25 UTC |
| Voice & TTS Migration Playbooks | [`playbooks/12-voice-migration-playbooks`](/playbooks/12-voice-migration-playbooks) | 2026-12-06 11:41 UTC |
| Tier-0 Router & Appliance Playbooks | [`playbooks/13-tier0-router-playbooks`](/playbooks/13-tier0-router-playbooks) | 2026-12-06 11:43 UTC |
| Cluster Health & Monitoring Playbooks | [`playbooks/14-cluster-health-playbooks`](/playbooks/14-cluster-health-playbooks) | 2026-12-06 11:55 UTC |
| Data Curation & Dataset Playbooks | [`playbooks/15-data-curation-playbooks`](/playbooks/15-data-curation-playbooks) | 2026-12-06 11:57 UTC |
| Ansible Playbook Reference – Full Catalog with Variables and Usage | [`playbooks/16-ansible-playbook-reference`](/playbooks/16-ansible-playbook-reference) | 2026-12-06 12:17 UTC |

## Operations & Migration
*Runbooks and migration procedures for OtterWiki, voice systems, and day-two operations.*

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| OtterWiki Migration Runbook | [`docs/10-otterwiki-migration-runbook`](/docs/10-otterwiki-migration-runbook) | 2026-12-06 10:45 UTC |

## Homelab Knowledge Index

| Topic | Page | Last Verified |
| :--- | :--- | :--- |
| Raphael Harvester Pipeline – Data Collection and Curation Flow | [`services/raphael-harvester-pipeline`](/services/raphael-harvester-pipeline) | 2026-12-06 12:20 UTC |
