# Case Study: Inter-VLAN SSH Connectivity Troubleshooting

**Domain:** Network Infrastructure / Linux Administration
**Environment:** Proxmox VE, Ubuntu Linux, UniFi Zone-Based Firewall
**Date:** November 2026
**Outcome:** Authorized connectivity restored

## Problem

An authorized device on a trusted network segment unexpectedly
lost SSH connectivity to an Ubuntu administrative workstation
running as a Proxmox virtual machine.

The objective was to restore access without weakening the
network's default-deny segmentation policy.

## Investigation

### 1. Verify the virtual machine

Reviewed Proxmox VM configuration, network adapter settings,
VLAN assignment, and guest agent functionality.

### 2. Verify the operating system

Confirmed that the Ubuntu network interface was operational,
routing was configured, and the SSH service was active.

### 3. Test connectivity

Used `ping` and `nc` to test network connectivity and
TCP port accessibility.

A successful local TCP connection established that the SSH
service was reachable from the virtualization host, but did
not prove cross-VLAN access was permitted.

### 4. Review firewall enforcement

Checked the Ubuntu firewall status, Proxmox firewall services,
and attempted packet captures.

The packet captures were inconclusive.

### 5. Inspect network firewall logs

UniFi firewall logs identified the attempted SSH connection
and showed that the default inter-zone block policy denied it.

This provided the decisive evidence.

## Root Cause

The UniFi zone-based firewall's default-deny policy blocked
the attempted SSH connection between the two network segments.

The reason the connection had previously worked was not
conclusively established.

## Remediation

- Established an authorized administrative device group.
- Configured fixed IP assignments for authorized devices.
- Created a targeted firewall allow rule.
- Preserved default-deny behavior for other traffic.

## Verification

Post-change ICMP connectivity was successful, with zero
packet loss in the recorded test.

Access restoration was also confirmed by the user.

A separate post-change SSH command transcript was not
retained in the incident record.

## Lessons Learned

1. Verify application and endpoint health before modifying policies.
2. Distinguish ICMP connectivity from TCP application access.
3. Test connectivity from the relevant source network.
4. Use firewall flow logs to confirm policy enforcement.
5. Preserve least-privilege access controls.
6. Separate confirmed root causes from unverified explanations.
7. Document remediation and post-change verification.

## Technologies

- Proxmox VE
- Ubuntu Linux
- SSH
- TCP/IP
- VLAN segmentation
- UniFi Zone-Based Firewall
- Linux network diagnostics

## Scope

This case study documents a real troubleshooting incident
in a personal infrastructure lab.

Internal IP addresses, host identifiers, and sensitive
firewall configuration details have been intentionally omitted.
