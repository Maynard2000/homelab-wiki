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
| Dev & Scripting | `bash`, `git`, `curl`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |

### Privilege & Sudo Configuration

The playbook enforces two sudo-related tasks to ensure remote management is frictionless:

1. **`/etc/sudoers` inclusion** — Confirms the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **Passwordless sudo for `maynard` and `wheel`** — Writes `/etc/sudoers.d/wheel` granting `NOPASSWD: ALL` to both the `maynard` user and the `wheel` group, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Unlike the `systemd`-based nodes, `appliance` manages services through **OpenRC**. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

These are managed via `ansible.builtin.service`, which abstracts the init system and works correctly with OpenRC.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses `state: present` or `state: started`—making it safe to re-run without side effects.

### Service Bringup

Per the **Service Bringup SOP**, `appliance` is listed as a valid node selection when deploying new services. The standard procedure applies:

1. **Select node** based on service requirements.
2. **Prepare directory** at `/opt/<service>`.
3. **Deploy service files**, secrets, and configuration.

Because `appliance` runs OpenRC rather than `systemd`, any new service deployed here will require an **OpenRC init script** (placed in `/etc/init.d/` and enabled via `rc-update add`) rather than a `systemd` unit file. This is a critical distinction from the `deploy_mapper.yml` pattern used on `systemd` nodes, which writes `.service` files to `/etc/systemd/system/` and uses `ansible.builtin.systemd` to enable and start them.

### Port & Service Registration

Currently, no services are registered in the `profile_infra.yaml` node profile for `appliance`. The `services.defined`, `services.detected`, and `services.future` arrays are all empty. When `dnsmasq` or `iptables` rules are formalized as managed services, they should be registered here with their port assignments and OpenRC unit names to maintain drift detection parity with the rest of the cluster.

### Future Role: SeaweedFS Volume

The `future` role designation of `seaweedfs-volume` indicates a planned expansion into distributed object storage. When this role is activated, it will likely require additional packages, a persistent data mount (contradicting the current diskless posture), and a new OpenRC service definition for the SeaweedFS volume server process.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power states, thermal events, and hardware configuration. `acpid` is the daemon that listens for ACPI events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint, making it ideal for containers and minimal appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. It is agentless, requiring only Python on the target node. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses and network configuration to devices on a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS and DHCP in one package. |
| **DHCP/DNS via dnsmasq** | `dnsmasq` is a compact tool that combines DNS forwarding/caching and DHCP serving, commonly used in small networks and homelabs. |
| **Diskless** | A node that boots and operates without a local persistent storage device, typically running entirely from RAM or a network boot (PXE). |
| **Drift** | A divergence between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile exactly. |
| **Idempotent** | A property of operations that can be applied repeatedly without changing the result beyond the initial application. Ansible tasks are designed to be idempotent. |
| **Init System** | The first process started at boot that manages all other processes. Common examples include `systemd` and `OpenRC`. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). Controls incoming, outgoing, and forwarded network traffic. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for streamlined automation access. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`, it uses runlevel scripts in `/etc/init.d/`. |
| **PXE** | Preboot Execution Environment. A protocol allowing a machine to boot from a network interface, essential for diskless nodes. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files, often used as an S3-compatible object store. |
| **SOP** | Standard Operating Procedure. A documented set of step-by-step instructions for routine operations, such as the Service Bringup SOP. |
| **SSH / SSHD** | Secure Shell — a cryptographic protocol for secure remote terminal access.

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:22 PM EST.*
