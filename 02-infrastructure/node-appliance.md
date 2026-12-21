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
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Dev tooling | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege Delegation

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This mirrors the access pattern used across other cluster nodes while respecting Alpine's stricter defaults.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services at provision time:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

These are managed via `ansible.builtin.service`, which abstracts the init system and works correctly with OpenRC.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting `hosts: appliance` with `become: true`. The playbook executes four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures the `/etc/sudoers.d` include directive exists.
3. **Sudoers drop-in** — writes the `wheel` sudoers file with `!requiretty` and `NOPASSWD` rules.
4. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The standard `ansible.builtin.systemd` module used in other playbooks (e.g., `deploy_mapper.yml`) does **not** apply here—use `ansible.builtin.service` or `community.general.openrc` instead.

### Ports & Network

No ports are currently registered in the node's profile (`services.defined: []`). The installed `dnsmasq` package defaults to port **53** (DNS) and `iptables` operates at the kernel netfilter layer. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift & State

The node's status is `active` across defined, detected, and future states with `drift: none`. No models are loaded (`loaded_models: []`), consistent with its role as a lightweight infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power states and respond to hardware events (lid close, power button). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init** | Initialization system — the first process started at boot that manages all other services. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **Netfilter** | The kernel-level packet filtering framework in Linux; `iptables` is the user-space tool for configuring it. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. It replaces `systemd` with simpler shell-based service scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab has a Service Bringup SOP for deploying new services consistently. |
| **Sudoers** | The configuration file (and `/etc/sudoers.d/` drop-ins) that controls which users may run commands as root and which commands they may run. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files; planned as a future role for this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:51 PM EST.*
