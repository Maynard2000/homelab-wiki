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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a dedicated drop-in file at `/etc/sudoers.d/wheel` granting full NOPASSWD sudo to both the `maynard` user and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability. No additional services (such as `dnsmasq` or `iptables`) are enabled by default in the playbook—they are installed but must be explicitly configured and started when needed.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it multiple times will converge the node to the desired state without duplication.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused tasks).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure.
4. **Enable and start** via OpenRC (`rc-service <name> enable && rc-service <name> start`).

### Key Differences from systemd Nodes

| Aspect | `appliance` (OpenRC) | Other nodes (systemd) |
|---|---|---|
| Service units | OpenRC init scripts | `.service` unit files |
| Enable command | `rc-update add` | `systemctl enable` |
| Start command | `rc-service start` | `systemctl start` |
| Package manager | `apk` | varies (apt, dnf, etc.) |

When deploying new services to this node, ensure unit files or init scripts are written for OpenRC compatibility. The `deploy_mapper.yml` playbook pattern (which writes systemd unit files) does **not** apply here—OpenRC equivalents must be authored manually or via a dedicated playbook.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml`. Currently, defined, detected, and future states all report `active` with `drift: none`, confirming the node is in sync with its declared configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for managing power states and hardware events |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System—translates domain names (e.g., `example.com`) to IP addresses |
| **Drift** | A mismatch between the declared (defined) configuration and the actual (detected) state of a node |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a specific host |
| **Init system** | The first process started at boot that manages all other services (OpenRC, systemd) |
| **IP** | Internet Protocol—addressing and routing system for network communications |
| **IaC** | Infrastructure as Code—managing infrastructure through machine-readable configuration files |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to systemd |
| **OS** | Operating System |
| **RAM** | Random Access Memory—volatile working memory |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files |
| **SOP** | Standard Operating Procedure—a documented step-by-step process |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access |
| **Sudo** | "Superuser Do"—allows permitted users to execute commands as another user (typically root) |
| **systemd** | The dominant init system and service manager on most modern Linux distributions |
| **TLA** | Three-Letter Acronym—an abbreviation formed from the initial letters of each word |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:37 AM EST.*
