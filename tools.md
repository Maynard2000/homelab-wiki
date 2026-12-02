# Available Tools

- **audit_node**: Runs a safe read-only baseline and disk audit on a target node from inventory.json.
- **check_docker**: Checks the status of Docker service and lists running containers on all cluster nodes.
- **cluster_health**: Run a fast, read-only health check across all discovered cluster nodes in inventory.json.
- **cluster_temps**: Report CPU and GPU temperatures in Celsius across all discovered cluster nodes in inventory.json.
- **cluster_uptime**: Reports uptime and 1-minute load average across all nodes in inventory.json.
- **create_tool**: ONLY call when the user explicitly asks to create, build, or make a new tool.
- **discover_nodes**: Scan the local LAN to discover SSH-accessible cluster nodes, detect their OS, init system, hardware, RAM, GPU, and Docker status, and update inventory.json and inventory.md.
- **fetch_url**: Fetch and extract readable plain text from a specific http/https URL.
- **git_sync**: Stage, commit, and push changes in an allowed local repo ("raphael" or "homelab-iac").
- **read_inventory**: List all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from inventory.json.
- **remember_fact**: Appends a bullet point to MEMORY.md with the provided fact.
- **save_skill**: Appends a validated multi-step runbook or workflow to SKILLS.md for future reuse.
- **stage_netboot**: Stage a hands-free netboot profile on the PXE server.
- **web_search**: Search the public web for up-to-date documentation, releases, or troubleshooting info.
- **wiki_read**: List all Markdown pages in http://wiki.home or read a specific page.
- **wiki_search**: Read-only keyword search across all .md pages in the OtterWiki repository on sandbox. Returns matching snippets only.
- **wiki_write**: Create or update a Markdown page in http://wiki.home and commit it to Git.
