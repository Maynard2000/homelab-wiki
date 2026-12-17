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
| Security | `openssl` |
| System utilities | `bash`, `curl`, `git`, `sudo` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via `ansible.builtin.service` with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — configures `/etc/sudoers` and `/etc/sudoers.d/wheel` for passwordless access.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid target node for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, which are used on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, while installed, is not yet enabled or configured via Ansible. When activated, it will typically bind to port **53** (DNS) and **67** (DHCP). Port availability should be verified before enabling.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which will add distributed storage capabilities to the cluster. This role is tracked in the profile under `roles.future` and is excluded from drift calculations until activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a specific host |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd` |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions |
| **SSH** | Secure Shell — a protocol for secure remote terminal access |
| **`systemd`** | The default init system and service manager on most modern Linux distributions |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase |
| **`dnsmasq`** | A lightweight, combined DNS forwarder and DHCP server |
| **`iptables`** | A user-space utility for configuring the Linux kernel packet filtering ruleset |
| **`seaweedfs`** | An open-source distributed object storage system designed for high performance |
| **Diskless** | A node that boots and operates without a local persistent disk, often relying on network boot or RAM-based filesystems |
| **Drift** | A discrepancy between the defined (intended) configuration and the detected (actual) state of a node |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:00 AM EST.*
