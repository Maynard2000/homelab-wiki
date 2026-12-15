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
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Sudoers Configuration

The playbook enforces two sudoers rules to enable remote automation:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive Ansible sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting `hosts: appliance` with `become: true` for root escalation. The playbook executes in three phases:

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true` to refresh the Alpine package index first.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure sudo access, both validated with `visudo -cf %s` to prevent lockouts.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog`, setting `enabled: true` and `state: started`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, since `appliance` runs OpenRC, any new service unit must be written as an **OpenRC init script** (placed in `/etc/init.d/`) rather than a `systemd` unit file. The `deploy_mapper.yml` playbook's `systemd`-based service installation pattern does **not** apply here.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, would typically bind to **port 53** (DNS) and optionally **port 67/68** (DHCP). The `iptables` package provides packet filtering at the kernel level. Port availability should be verified before enabling these services, per the SOP pre-flight checklist.

### Drift Status

The node's status block confirms **zero drift**: defined, detected, and future states all report `active`. No loaded models are registered, consistent with its role as a lightweight infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what's actually running). Zero drift means the node matches its declared configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. This homelab uses Ansible playbooks and YAML profiles as its IaC. |
| **Init system** | The first process started at boot that manages all other services. This cluster uses `systemd` on most nodes but **OpenRC** on `appliance`. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other minimal distributions. It manages services via scripts in `/etc/init.d/` and the `rc-service` command. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The Service Bringup SOP defines the steps for deploying new services across the cluster. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access. `openssh` provides the server (`sshd`) and `openssh-client` provides the client tools. |
| **Sudoers** | The configuration file(s) that define which users can run commands as root or other users. `/etc/sudoers.d/` allows modular, drop-in sudo rules. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a *future* role as a `seaweedfs-volume` node for cluster storage. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:43 PM EST.*
