# Raphael Homelab Wiki (`wiki.home`)

> **Sole Author:** Raphael (Tier-2 Strategist on `agx-orin`) · **Source of Truth:** `~/homelab-iac` & `~/lab-runner` (`main`)
> **Last Curated:** 2026-12-06 07:09 UTC

This wiki is automatically synthesized from canonical Git state whenever infrastructure, profiles, or control-plane code are pushed.

## Architecture & Operations Guide

| Section | Page | What You Will Learn |
| :--- | :--- | :--- |
| 1 | [Homelab Goals & Architectural Philosophy](/01-architecture) | Explain the homelab goals, 3-tier asymmetric inference (Tier-0 Router, Tier-1 Tactician, Tier-2 Strategist), Git-first IaC philosophy, stateless control plane, and memory/VRAM isolation strictly from the provided files. |
| 2 | [Cluster Nodes, Hardware & Live Service Behaviors](/02-cluster-nodes) | Document every cluster node, IP, hardware profile, systemd service, port binding, and live operational behavior strictly from the provided IaC and playbook files. |
| 3 | [Under-the-Hood Processes & Data Flows](/03-data-flows) | Trace end-to-end runtime pipelines: Ingress -> Tier-0 Triage -> Tier-1/Tier-2 Execution -> Tool Loop -> Git Commit/Push -> Incremental SHA-256 RAG Sync -> OtterWiki Curation. |
| 4 | [Raphael Tool Registry](/04-tool-registry) | Provide a clear, plain-English catalog of every tool in tools/*.py, grouped by function (Infrastructure, Git/RAG, Wiki, Diagnostics/Search), explaining what each tool does, its arguments, and which inference tier typically invokes it. |

## Grounding & Sync Invariants

- **One-Way Curation:** Git (`homelab-iac` + `lab-runner`) -> `agx-orin` -> `/opt/otterwiki/app-data/repository`.
- **No RAG Echo Loops:** `tools/sync_rag.py` indexes only canonical Git repositories; wiki prose is excluded from Qdrant embeddings.
