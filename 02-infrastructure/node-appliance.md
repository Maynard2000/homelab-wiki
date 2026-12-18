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
| System / Disk | `dosfstools`, `e2fsprogs`, `acpid` |
| Language / Tooling | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `curl` |
| Shell / Privileges | `bash`, `sudo`, `openssl` |

### User & Privilege Setup

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow non-interactive sudo usage from Ansible and SSH sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache refresh.
2. **Sudoers configuration** — `lineinfile` ensures the include directive exists; `copy` writes the wheel sudoers drop-in with `visudo` validation.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Port & Network Considerations

No services are currently registered in the node's profile with defined ports. When `dnsmasq` is activated, it will bind to the standard DNS port **53** (UDP/TCP) and DHCP port **67** (UDP). Port availability should be verified before enabling these services, per the SOP pre-flight checklist.

### Drift & State

The node's status shows `defined: active`, `detected: active`, and `drift: none`, confirming that the live configuration matches the operator-authored intent. The `loaded_models` list is empty, consistent with its role as an infrastructure node rather than an inference or compute node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events like sleep, shutdown, and thermal alerts. `acpid` is the daemon that listens for these events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A state where the live configuration of a node diverges from the operator-defined intent in the IaC (Infrastructure as Code) repository. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without being prompted for a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving the same role as `systemd` on most other Linux distros. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **Syslog** | The system logging facility on Linux; `syslog` here refers to the daemon that collects and stores system messages. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:02 AM EST.*
