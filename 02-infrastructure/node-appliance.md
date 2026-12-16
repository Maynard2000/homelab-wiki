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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because `appliance` runs OpenRC rather than `systemd`, service management uses the `ansible.builtin.service` module, which delegates to OpenRC on Alpine. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection when deploying new services that fit its resource profile. The standard procedure applies:

1. **Select node** — `appliance` is listed in the inventory for service placement.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service artifacts** — Copy binaries, configs, or containers.
4. **Register the service** — Add an OpenRC init script or enable the service via `rc-service`.

### Key Considerations

- **No systemd units.** Service unit files written for other cluster nodes (which use `systemd`) will not work here. OpenRC init scripts or `rc.conf` entries are required instead.
- **No registered services yet.** The profile shows an empty `services.defined` list. Any service deployed to this node should be registered in the profile YAML to maintain drift detection.
- **Future seaweedfs role.** When the `seaweedfs-volume` role is activated, additional packages and an OpenRC service for the SeaweedFS volume server will need to be added to the playbook and profile.

### Drift Status

The node reports `drift: none`, meaning the detected state matches the defined state exactly. The detected roles (`diskless-alpine-node`) align with the defined roles, and no unexpected services or configuration changes have been observed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage systems over SSH. Idempotent by design. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its configuration exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `seaweedfs-volume` role indicates this node may host storage volumes. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend it modularly. |
| **syslog** | The system logging facility. On Alpine, the `syslog` service runs a logging daemon (e.g., BusyBox syslogd or syslog-ng). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:07 AM EST.*
