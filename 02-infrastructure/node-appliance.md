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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level access. The playbook executes in a straightforward sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — Ensures the sudoers drop-in directory exists, then writes the wheel/maynard privilege file with validation via `visudo -cf`.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because the node uses OpenRC, any systemd unit files from other nodes' playbooks (e.g., the `deploy_mapper.yml` pattern using `/etc/systemd/system/`) will **not** work here. Service units must be authored as OpenRC init scripts instead.

### Ports & Network

No services are currently registered in the node's profile with defined ports. The `dnsmasq` and `iptables` packages are installed but no port bindings are declared in the profile YAML. When configuring `dnsmasq`, standard ports 53 (DNS) and 67/68 (DHCP) would apply.

### Drift Status

The node reports zero drift: defined, detected, and future states are all aligned. The defined role `diskless-alpine-node` matches the detected role, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. The `acpid` daemon listens for ACPI events (e.g., power button press, lid close). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint (~5 MB base), making it ideal for minimal appliances and containers. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. It is agentless, requiring only Python on the target. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve as a lightweight DHCP server. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. It is the primary infrastructure service intended for this node. |
| **Drift** | In this homelab's state model, drift is the difference between the *defined* (operator-authored intent) and *detected* (machine-observed reality) states. Zero drift means the node matches its intended configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (here, YAML playbooks and profiles) rather than manual configuration. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (netfilter). Used for firewalling, NAT, and traffic shaping. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages system services and runlevels, serving as an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` node for cluster storage. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations, such as the Service Bringup SOP referenced here. |
| **SSH / SSHD** | Secure Shell — a cryptographic protocol for secure remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Syslog** | The system logging facility on Unix-like systems. The `syslog` daemon collects and stores log messages from system services and the kernel. |
| **Wheel Group** | A traditional Unix group (`wheel`) whose members are granted administrative/sudo privileges. Here it is configured alongside the `maynard` user for passwordless root access. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:47 AM EST.*
