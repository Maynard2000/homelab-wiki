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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is also set, allowing sudo from non-interactive sessions (e.g., Ansible over SSH without a TTY).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote manageability and basic system operation. No additional services (such as `dnsmasq` or `iptables`) are enabled by default in the current playbook—they are installed but must be explicitly configured and started when needed.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent and safe to re-run.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused tasks).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure OpenRC init scripts (not systemd units).

### Key Considerations

- **No systemd units.** All service definitions must use OpenRC init scripts (`/etc/init.d/<service>`), not `/etc/systemd/system/` unit files.
- **No registered ports.** The node currently has no services registered in `profile_infra.yaml`, so port allocation is open.
- **Diskless operation.** The node is designed to run without persistent local storage, which constrains services that require local state.
- **Future seaweedfs role.** When the `seaweedfs-volume` role is activated, the node will need additional packages and a data mount strategy compatible with diskless operation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Common in containers and minimal deployments. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **IaC** | Infrastructure as Code. Managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure. A documented set of steps for performing a routine operation. |
| **SSH / SSHD** | Secure Shell (protocol) / Secure Shell Daemon (server software). Enables encrypted remote terminal access. |
| **Syslog** | The system logging facility on Unix-like systems. Collects and stores log messages from services and the kernel. |
| **TTY** | Teletypewriter. In modern contexts, refers to a terminal session. `!requiretty` allows sudo without an interactive terminal. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:13 PM EST.*
