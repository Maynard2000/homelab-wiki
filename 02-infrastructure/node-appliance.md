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
| Security | `openssl` |
| System | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set so that Ansible and scripted tasks can execute sudo commands without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module with OpenRC-compatible semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—every task uses `state: present` or `state: started`—making it safe to re-run for drift correction.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on resource fit (lightweight, always-on workloads).
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** using OpenRC conventions (not `systemd` unit files).
4. **Enable and start** via `ansible.builtin.service` with OpenRC.

> **Important:** Do not use `ansible.builtin.systemd` on this node. The `deploy_mapper.yml` playbook's systemd unit pattern does not apply here. OpenRC init scripts or service files must be used instead.

### Ports & Network

No services are currently registered in the node profile with defined ports. The installed `dnsmasq` package will bind to standard DNS ports (53/UDP, 53/TCP) when activated, and `iptables` operates at the kernel netfilter layer. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` under the `appliance` key. Current state shows `defined: active`, `detected: active`, and `drift: none`—indicating the live system matches the declared intent. The `future` role of `seaweedfs-volume` is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event handling. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **Drift** | The difference between declared configuration (intent) and actual observed state on a live system. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name specifying a particular host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code—managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol—the addressing and routing protocol underlying network communication. |
| **iptables** | A user-space utility for configuring Linux kernel firewall rules (netfilter packet filtering). |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell—a cryptographic protocol for secure remote terminal access to a machine. |
| **SSHD** | The SSH daemon—the server-side process that accepts incoming SSH connections. |
| **Syslog** | The system logging service that collects and stores log messages from the OS and applications. |
| **TTY** | Teletypewriter—a text-based terminal interface; `!requiretty` allows sudo without one. |
| **Wheel** | A traditional Unix group name for administrative users with elevated privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:00 AM EST.*
