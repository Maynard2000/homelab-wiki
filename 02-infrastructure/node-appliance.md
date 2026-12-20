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

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers` include directive** — ensures the line `#includedir /etc/sudoers.d` is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set. The file is owned by `root:root` with mode `0440`.

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled via `ansible.builtin.service` with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned exclusively through the `appliance.yml` playbook in the `homelab-iac` repository. Key characteristics:

- **Target host:** `appliance` (defined in `inventory.json`)
- **Privilege escalation:** `become: true` (runs as root)
- **Package manager:** `community.general.apk` (Alpine's native package manager)
- **Variable:** `appliance_user` is set to `maynard`

The playbook is idempotent—re-running it will not duplicate packages or sudoers entries.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

Since the node uses OpenRC, service unit files must follow the `/etc/init.d/` convention rather than the `/etc/systemd/system/` convention used on other cluster nodes.

### Future Role: SeaweedFS Volume

The node YAML declares a future role of `seaweedfs-volume`, indicating a planned expansion into distributed object storage. This role is not yet active and is excluded from drift calculations per the profile's state semantics.

### Drift Status

The node's status block confirms:

- **Defined:** active
- **Detected:** active
- **Future:** active
- **Drift:** none

The node is fully aligned with its declared intent. No configuration discrepancies exist between the operator-authored profile and the machine-observed reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol — the addressing system that identifies devices on a network. |
| **iptables** | A user-space program for configuring the Linux kernel's packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions (used by other homelab nodes). |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, SSH). |
| **YAML** | YAML Ain't Markup Language — a human-readable data serialization format used for configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:28 AM EST.*
