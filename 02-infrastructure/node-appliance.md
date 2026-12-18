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
| Runtime & Dev | `python3`, `py3-pip`, `py3-virtualenv`, `git` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

### Service Bringup

Per the cluster's Service Bringup SOP, `appliance` is a valid node selection for deploying new services. The standard procedure applies:

1. **Select node** based on resource requirements.
2. **Prepare directory** at `/opt/<service>`.
3. **Deploy service** files and configure.

However, because `appliance` runs OpenRC, any systemd unit files from standard playbooks (e.g., `deploy_mapper.yml`) will **not** work directly. Service units must be written as OpenRC init scripts and placed in `/etc/init.d/`, then enabled with `rc-update add <service> default`.

### Port & Network Considerations

No services are currently registered with defined ports in the node profile. When deploying new services, verify port availability per the SOP pre-flight checklist. The node's `dnsmasq` installation suggests it may serve DNS (port 53) or DHCP (port 67/68) at some point, though these are not formally registered in the profile.

### Drift Monitoring

The node's status shows `defined: active`, `detected: active`, and `drift: none`, meaning the live system matches the declared intent exactly. The `profile_infra.yaml` snapshot tracks this state and will flag any divergence during periodic reviews.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event handling |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux (equivalent to `apt` or `dnf`) |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System—translates domain names (e.g., `example.com`) to IP addresses |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks |
| **Drift** | A state where the live configuration of a node diverges from its declared intent in the profile |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host (e.g., `appliance.homelab.local`) |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall) |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions (alternative to `systemd`) |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing tasks |
| **SSH** | Secure Shell—a cryptographic protocol for secure remote terminal access |
| **Systemd** | The dominant init system and service manager on most modern Linux distributions |
| **Sudoers** | The configuration file(s) that define which users may run commands as superuser and which commands they may run |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:01 AM EST.*
