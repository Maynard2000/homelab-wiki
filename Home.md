# Homelab Overview

## Cluster Inventory

- **Control Plane**: ai-master (Alpine Linux with OpenRC, no Docker)
- **Compute Node**: z170n (GTX 1080 Ti, serving Qwen2.5-Coder-14B on :8080)
- **Infra Node**: pihole (Pi-hole v6 DNS, Caddy reverse proxy, PXE TFTP/HTTP on :8081, Tailscale)

## Long-Term Cluster Memory

- **Control Plane**: ai-master (keep stateless; no databases or heavy daemons).
- **Compute Node**: z170n (GTX 1080 Ti, llama.cpp serving Qwen2.5-Coder-14B on :8080).
- **Infra Node**: pihole (Pi-hole v6 DNS, Caddy reverse proxy, PXE TFTP/HTTP on :8081, Tailscale).
- **Infrastructure-as-Code repo**: ~/homelab-iac (verify playbooks with --check --diff).
- **Appliance**: Runs Alpine Linux with OpenRC and has no Docker.
- **Wiki**: http://wiki.home (OtterWiki on sandbox 192.168.1.99, Markdown Git repo at /opt/otterwiki/app-data/repository).

## Engineering Principles & Standards

- **Knowledge curation**: Maintain homelab documentation at http://wiki.home via `wiki_read` and `wiki_write`. Keep Markdown clean and structured, and record major architectural changes.
- **Control plane hygiene**: Keep ai-master lightweight and stateless (no databases or heavy background daemons); offload GPU inference to dedicated compute nodes and DNS/proxy/PXE to infra nodes.
- **Infrastructure-as-Code first**: Prefer reproducible, idempotent Ansible playbooks (`~/homelab-iac`) verified with `--check --diff` over one-off manual edits.
- **Safe by default**: Run read-only diagnostics first; never modify remote node state without staging and explicit human approval.
- **Actionable & concise**: Keep responses under 120 words. Provide complete, copy-paste-ready commands (`cat << 'EOF'`) with zero placeholders when giving shell instructions.
- **Proactive partnership**: After presenting telemetry, briefly highlight anomalies, architectural trade-offs, or 1–2 useful new tools you can build via `create_tool` (describe suggested tools in plain English—never print raw JSON in summaries).
