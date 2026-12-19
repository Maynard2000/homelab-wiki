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

### Sudo & Access Control

The playbook enforces two critical access-control tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — Grants both the `maynard` user and the `wheel` group full `NOPASSWD: ALL` sudo access via `/etc/sudoers.d/wheel` (mode `0440`). The `!requiretty` default is set to allow non-interactive Ansible execution.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, targeting `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—re-running it will converge the node to the defined state without duplication.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-facing tasks are ideal here).
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service** — Install binaries, configure, and enable via OpenRC.

> **Important:** Because this node uses OpenRC, service unit files are **not** systemd `.service` units. Use OpenRC init scripts in `/etc/init.d/` and enable them with `rc-update add <service> default`.

### Port Considerations

No services are currently registered in the node profile, meaning all ports are available. When deploying `dnsmasq` or similar services, verify port availability per the SOP pre-flight checklist. Standard ports to be aware of:

| Service | Default Port |
|---|---|
| `dnsmasq` (DNS) | `53` (UDP/TCP) |
| `dnsmasq` (DHCP) | `67` (UDP) |
| `sshd` | `22` |

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` with three-state semantics:

- **Defined:** Operator-authored intent (active).
- **Detected:** Machine-observed reality (active).
- **Future:** Planned work (`seaweedfs-volume` role).

Current drift is **none**—the node matches its defined state exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other processes. This node uses OpenRC; most others use systemd. |
| **IP** | Internet Protocol — the addressing and routing protocol that forms the basis of internet communication. |
| **iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers option allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to systemd. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudo** | "Superuser Do" — allows permitted users to execute commands with root (administrator) privileges. |
| **Syslog** | A system logging standard and daemon for collecting and storing log messages on Linux. |
| **VRAM** | Video RAM — memory on a graphics processing unit (GPU). Not applicable to this node but referenced in the SOP. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:34 PM EST.*
