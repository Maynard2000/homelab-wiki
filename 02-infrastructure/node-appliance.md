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
| Dev & Scripting | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `curl` |

### User & Privilege Setup

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set so that Ansible and scripted tasks can execute sudo commands without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the minimum viable services for a headless, always-on appliance. No additional services (e.g., `dnsmasq`) are enabled by default in the current playbook—they are installed but not yet activated.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent and safe to re-run.

### Service Bringup

Per the homelab Service Bringup SOP, deploying a new service on `appliance` follows the standard procedure:

1. **Select node** — `appliance` is listed as a valid target in the inventory.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place binaries, configs, and OpenRC init scripts.
4. **Enable and start** — Use `ansible.builtin.service` with `enabled: true` and `state: started`.

Note that the `deploy_mapper.yml` playbook pattern (which installs `systemd` unit files) does **not** apply to `appliance`. On this node, service units must be written as OpenRC init scripts in `/etc/init.d/` and registered with `rc-update add <service> default`.

### Port & Network Considerations

No services are currently registered in the node profile with specific ports. When `dnsmasq` is activated, it will bind to the standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any new service, per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` with three-state semantics:

- **Defined:** `active` — operator intent
- **Detected:** `active` — machine-observed reality
- **Drift:** `none` — no divergence between intent and reality

This clean state confirms the node is operating exactly as configured.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | In this homelab's context, the difference between the operator's defined intent and the machine's detected actual state. Zero drift means perfect alignment. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **TTY** | Teletypewriter — in modern usage, a text-based terminal session. `!requiretty` allows sudo without an interactive terminal. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:51 AM EST.*
