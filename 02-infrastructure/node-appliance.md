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
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| System & filesystem | `dosfstools`, `e2fsprogs`, `acpid` |
| Language & tooling | `python3`, `py3-pip`, `py3-virtualenv`, `git` |
| Shell & utilities | `bash`, `curl`, `sudo` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. This enables automated Ansible tasks and convenient administrative access without interactive password prompts. The `!requiretty` default is set to allow sudo from non-terminal contexts such as SSH command execution.

### OpenRC Services

The following services are enabled and started at boot via [OpenRC](/glossary#openrc):

- **sshd** — [SSH](/glossary#ssh) daemon for remote access
- **acpid** — [ACPI](/glossary#acpi) event daemon for power-button and lid events
- **syslog** — system logging daemon

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root escalation. The playbook performs three core tasks:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers configuration** — ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes the `wheel` sudoers drop-in file.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via `ansible.builtin.service`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` as the target node.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Ports

No service ports are currently registered in the node profile. The `dnsmasq` package, when activated, will bind to standard DNS ports (53/UDP, 53/TCP). Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Future Plans

The node's `future` role is `seaweedfs-volume`, indicating planned participation in distributed object storage. No future services are currently defined in the profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling (sleep, lid close, power button). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving as an alternative to systemd. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file(s) that define which users may run commands as another user (typically root) and under what conditions. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; not used on this node. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of objects/files with horizontal scalability. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:34 AM EST.*
