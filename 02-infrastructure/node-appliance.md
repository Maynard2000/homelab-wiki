# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| System Utilities | `bash`, `curl`, `git`, `sudo` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Remote Access | `openssh-client` |

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with full passwordless sudo access. It also grants the `wheel` group the same privilege level. The sudoers configuration is written to `/etc/sudoers.d/wheel` with mode `0440` and validated via `visudo -cf` to prevent syntax errors. The main `/etc/sudoers` file is ensured to include the `/etc/sudoers.d` drop-in directory.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will converge the node to the desired state without side effects.

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the central inventory via variable interpolation (`${INVENTORY.appliance.*}`). The node is marked `registered: true`, meaning it is actively managed and tracked in the homelab inventory.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for deploying new services. The standard procedure applies:

1. **Select node** based on service requirements.
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service** artifacts and configure.

Since the node runs OpenRC, any new service units must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical distinction—playbooks that deploy `systemd` units (such as `deploy_mapper.yml`) will not work on this node without adaptation.

### Drift Monitoring

The node's status is tracked across three dimensions:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

No drift means the node's actual state matches the operator-defined intent exactly. The `loaded_models` list is empty, consistent with its role as an infrastructure node rather than an inference or compute node.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which would add distributed object storage capability to the cluster. This role is tracked in the `future` array of the node's role definitions and is excluded from drift calculations until activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—a standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. |
| **APK** | Alpine Package Keeper—the package manager used by Alpine Linux (similar to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System—translates human-readable domain names (like `example.com`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. Services are managed via scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell—an encrypted protocol for remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions (used by most other homelab nodes, but not `appliance`). |
| **TLA** | Three-Letter Acronym—an abbreviation formed from the initial letters of each word in a phrase (e.g., DNS, SSH). |
| **Drift** | A mismatch between the operator's defined intent (what *should* be configured) and the detected reality (what *is* actually configured). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:24 AM EST.*
