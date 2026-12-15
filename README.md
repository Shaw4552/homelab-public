# Enterprise-Style Homelab Infrastructure Portfolio

## Operational Case Studies

### Active Directory Workstation Enrollment Troubleshooting

Investigated Windows workstation domain enrollment issues
in a virtualized Microsoft enterprise training environment.

Validated Active Directory DNS discovery, LDAP and Kerberos
connectivity, Windows Time synchronization, and domain
administrator authentication.

Successfully joined the workstation to the domain and
verified computer trust and domain-based time synchronization
after restarting.

[Read the complete case study](docs/case-studies/active-directory-domain-join-troubleshooting.md)


### Linux DNS Resolution Failure Following Infrastructure Migration

Diagnosed a host-level DNS resolution failure in an Ubuntu
environment running containerized Pi-hole and Unbound services.

Isolated obsolete DNS assignments and Docker macvlan
connectivity constraints through targeted resolver testing,
network inspection and configuration analysis.

Restored DNS resolution and HTTPS connectivity using a
validated, rollback-protected Netplan change without
rebooting the server or restarting its DNS containers.

[Read the complete case study](docs/case-studies/linux-dns-resolution-troubleshooting.md)


### Inter-VLAN SSH Connectivity Troubleshooting

Investigated an SSH connectivity failure between segmented
networks in a Proxmox and Ubuntu environment.

Validated VM configuration, Linux networking, SSH availability,
and firewall enforcement. Identified the blocking UniFi
zone-based firewall policy and restored authorized access
while preserving default-deny segmentation.

[Read the complete case study](docs/case-studies/inter-vlan-ssh-troubleshooting.md)


### Linux Mint Wi-Fi Recovery

Diagnosed and resolved a persistent Broadcom Wi-Fi failure involving NetworkManager, kernel authentication events, incomplete driver capabilities, DKMS compilation, GRUB rollback, and Debian package recovery.

The repair restored dual-band Wi-Fi using a compatible kernel and the Broadcom STA driver while preserving a tested rollback path throughout the change.

[Read the complete case study →](docs/case-studies/linux-mint-broadcom-wifi-recovery.md)


## Overview

This repository documents a multi-site homelab environment designed around enterprise infrastructure, networking, security, monitoring, automation, and operational reliability.

The environment is used as a hands-on platform for building and maintaining practical skills across:

* network engineering
* systems administration
* Linux infrastructure
* virtualization
* containerized services
* monitoring and observability
* DNS architecture
* security segmentation
* troubleshooting
* infrastructure documentation

The lab is intentionally designed to resemble a small enterprise environment rather than a collection of isolated home services.

---

## Architecture

### Current Multi-Site Topology

The current environment spans two sites connected through a site-to-site VPN and includes segmented VLANs, centralized DNS, virtualization, monitoring, storage, and application services.

[View the full multi-site topology](./diagrams/full-multisite-topology.md)

### Historical Diagrams

Earlier architecture diagrams are retained under [`diagrams/archive/`](./diagrams/archive/) to document the evolution of the environment.

---

## Core Infrastructure

The environment includes:

* Proxmox VE virtualization
* Linux virtual machines and LXC containers
* Docker-based application services
* UniFi routing, switching, and wireless infrastructure
* multi-site connectivity
* segmented VLAN architecture
* site-to-site VPN connectivity
* centralized DNS
* internal HTTPS and PKI
* infrastructure monitoring and observability
* operational backup and recovery procedures

---

## Networking and Security

The network follows a trust-based segmentation model.

```text
Admin
↓
Infrastructure
↓
Servers
↓
Trusted / Work
↓
Media Services
↓
Entertainment
↓
Restricted Users
↓
IoT
↓
Guest
↓
Quarantine
```

Inter-VLAN communication is controlled through explicit firewall policy.

The design follows a deny-by-default approach where access between trust zones is permitted only when required.

Key networking concepts demonstrated include:

* VLAN segmentation
* firewall policy design
* inter-VLAN routing
* multi-site architecture
* wireless network segmentation
* VPN architecture
* infrastructure service isolation
* controlled DNS access
* least-privilege access patterns

---

## DNS Infrastructure

DNS services are built around Pi-hole and Unbound.

The architecture demonstrates:

* recursive DNS resolution
* DNS filtering
* centralized policy management
* local DNS records
* multi-site DNS services
* DNSSEC validation
* service redundancy
* infrastructure naming
* troubleshooting and validation workflows

Detailed DNS documentation is available in:

* [`06-dns-architecture.md`](./06-dns-architecture.md)

---

## Virtualization and Systems Administration

The lab uses Proxmox VE as the primary virtualization platform.

Workloads include:

* Linux LXC containers
* Linux virtual machines
* containerized infrastructure services
* monitoring platforms
* application services
* administrative workstations

Operational tasks include:

* service deployment
* storage configuration
* container lifecycle management
* Linux troubleshooting
* network troubleshooting
* backup and recovery
* infrastructure validation

---

## Monitoring and Observability

The environment uses a layered monitoring and observability architecture rather than relying on a single platform.

The current stack includes:

* Uptime Kuma for availability and reachability monitoring
* LibreNMS with SNMPv3 for network-device, interface, traffic, and error monitoring
* Prometheus for time-series infrastructure and Proxmox metrics
* Grafana for dashboards and visualization

The Prometheus environment includes a dedicated Proxmox monitoring integration using a read-only API identity and restricted exporter access.

The implementation demonstrates:

* least-privilege API access
* Proxmox API monitoring
* TLS certificate validation
* internal certificate-authority trust
* segmented monitoring traffic
* restricted exporter exposure
* Prometheus target validation
* Grafana dashboard integration
* DNS and firewall troubleshooting
* monitoring backup and recovery

Monitoring covers infrastructure such as:

* Proxmox hosts and guests
* Linux systems and containers
* UniFi networking devices
* application infrastructure
* DNS systems
* network availability
* service health
* virtualization resource usage

The monitoring environment is documented separately in the public project:

[**enterprise-monitoring-observability**](https://github.com/Shaw4552/enterprise-monitoring-observability)

That project documents the monitoring architecture, deployment process, troubleshooting, operational validation, runbooks, and recovery procedures.

---

## Internal HTTPS and PKI

Internal services use HTTPS through a centralized reverse proxy and private certificate authority architecture.

The environment includes experience with:

* Caddy
* reverse proxy configuration
* internal DNS names
* TLS certificates
* private certificate authorities
* certificate trust distribution
* service publishing
* HTTPS troubleshooting

---

## Automation and Change Management

Infrastructure changes are increasingly managed through Git-based workflows.

Practices include:

* Git repositories as infrastructure documentation
* branch-based changes
* pull request workflows
* deployment scripts
* validation scripts
* rollback procedures
* change documentation
* GitHub Actions and CI/CD concepts

This provides a repeatable and auditable approach to infrastructure changes.

---

## Incident Investigation and Troubleshooting

The lab also serves as a platform for documenting real infrastructure incidents.

Case studies include:

### Proxmox Intel I217-LM Network Instability

[`projects/incident-investigation/proxmox-i217lm-network-instability.md`](./projects/incident-investigation/proxmox-i217lm-network-instability.md)

Demonstrates:

* network interface troubleshooting
* Linux diagnostics
* Proxmox host investigation
* root-cause analysis
* remediation documentation

### Recursive DNS Hardening

[`projects/incident-investigation/recursive-dns-hardening.md`](./projects/incident-investigation/recursive-dns-hardening.md)

Demonstrates:

* DNS troubleshooting
* recursive resolver hardening
* DNSSEC validation
* infrastructure validation
* production-style change documentation

---

## Technologies

### Networking

* Ubiquiti UniFi
* VLANs
* firewall policy
* site-to-site VPN
* WireGuard
* OpenWrt

### Systems

* Windows Server
* Windows 11 Enterprise
* Active Directory Domain Services
* PowerShell
* Windows Time Service
* Proxmox VE
* Linux
* LXC
* Docker
* Bash

### Infrastructure Services

* Pi-hole
* Unbound
* Caddy
* internal PKI

### Monitoring and Observability

* Prometheus
* Grafana
* LibreNMS
* Uptime Kuma
* SNMPv3
* Proxmox VE API monitoring
* Node Exporter
* service monitoring
* infrastructure alerting

### DevOps and Operations

* Git
* GitHub
* GitHub Actions
* CI/CD workflows
* shell scripting
* change management
* runbooks
* technical documentation

---

## Skills Demonstrated

This environment demonstrates practical experience with:

* Windows workstation domain enrollment
* Active Directory administration (guided lab)
* Domain authentication troubleshooting
* Windows Time Service configuration
* PowerShell remote administration
* Computer secure channel validation
* infrastructure architecture
* network engineering
* Linux systems administration
* virtualization
* container administration
* network segmentation
* firewall policy
* DNS infrastructure
* VPN architecture
* monitoring and observability
* Prometheus and Grafana
* SNMPv3
* API integration
* least-privilege access control
* reverse proxy architecture
* PKI and TLS
* troubleshooting and root-cause analysis
* backup and recovery
* incident response
* automation
* Git workflows
* technical documentation
  
---

## Repository Documentation

Detailed infrastructure documentation includes:

* [`00-network-overview.md`](./00-network-overview.md)
* [`01-ip-addressing-plan.md`](./01-ip-addressing-plan.md)
* [`02-vlan-design.md`](./02-vlan-design.md)
* [`03-firewall-policy.md`](./03-firewall-policy.md)
* [`04-wireless-design.md`](./04-wireless-design.md)
* [`05-vpn-architecture.md`](./05-vpn-architecture.md)
* [`06-dns-architecture.md`](./06-dns-architecture.md)
* [`07-network-topology.md`](./07-network-topology.md)
* [`architecture.md`](./architecture.md)

---

## Current Focus

The environment continues to evolve in the following areas:

* monitoring baselines and actionable alerting
* infrastructure automation
* centralized logging
* backup validation
* service resiliency
* configuration management
* improved operational documentation

---

## Purpose

The purpose of this project is to demonstrate hands-on infrastructure engineering experience through a real, actively maintained environment.

Rather than documenting theoretical designs alone, the repository focuses on systems that are deployed, operated, monitored, troubleshot, improved, and maintained over time.

This provides practical experience relevant to roles including:

* Systems Administrator
* Infrastructure Engineer
* Network Engineer
* NOC Analyst
* Technical Support Engineer
* IT Operations Engineer

---

## Public Repository Notice

This repository contains sanitized infrastructure documentation.

Public IP addresses, credentials, secrets, tokens, private keys, internal identifiers, and sensitive operational configuration are intentionally excluded or modified before publication.

Network names, identifiers, and service descriptions may be generalized for public documentation while preserving the implemented security boundaries, architecture, and policy relationships.
