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
| Dev tooling | `git`, `bash`, `curl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, and writes a dedicated file at `/etc/sudoers.d/wheel` with `NOPASSWD: ALL` rules. All sudoers changes are validated with `visudo -cf` to prevent lockouts.

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled via the `ansible.builtin.service` module (which abstracts the init system). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures the include directory exists, then writes the `wheel` drop-in file.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the cluster's Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` runs OpenRC, any new service unit files must use OpenRC init scripts rather than `systemd` unit files. This is a critical difference from nodes like `agx-orin` or `maynard-Z170N-Gaming-5`, where services are managed via `systemd` `.service` units with `WantedBy=multi-user.target`.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and ready to bind to standard DNS (port 53) and DHCP (port 67/UDP) when configured. `iptables` operates at the kernel level and does not require a dedicated port.

### Drift Status

The node reports **zero drift**: defined state, detected state, and future state are all aligned at `active`. No loaded models are present, consistent with its role as a lightweight infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what the machine actually reports). Zero drift means the node matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.lan`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (here, Ansible playbooks and YAML profiles) rather than manual configuration. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages system services and boot processes as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The cluster's Service Bringup SOP defines the steps for deploying new services on any node. |
| **Sudoers** | The configuration file (and drop-in directory) that controls which users can run commands as root or other users. Misconfiguration can lock out administrative access, hence the `visudo` validation step. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a *future* role as a `seaweedfs-volume` node, meaning it may store data chunks in a distributed storage cluster. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:16 AM EST.*
