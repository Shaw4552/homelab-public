# Case Study: Linux DNS Resolution Failure Following Infrastructure Migration

**Domain:** Linux Administration / Network Infrastructure
**Environment:** Proxmox VE, Ubuntu Linux, Docker, Pi-hole, Unbound
**Date:** December 2026
**Outcome:** Host DNS resolution and HTTPS connectivity restored

## Problem

Following an infrastructure migration, an Ubuntu server
hosting containerized DNS services experienced host-level
DNS resolution failures.

The host could not retrieve Ubuntu release metadata,
despite its DNS containers remaining operational and
other network clients successfully resolving public domains.

The objective was to restore host connectivity without
interrupting operational DNS services.

## Investigation

### 1. Verify DNS service health

Tested Pi-hole and Unbound independently and confirmed
successful DNS resolution from another network workstation.

This established that the client-facing DNS service
was operational during testing.

### 2. Inspect the host resolver

Used `resolvectl status` and `netplan get` to inspect
active and persistent DNS configuration.

The host retained obsolete DNS server addresses from
the previous infrastructure environment.

DHCP-provided DNS was explicitly disabled.

### 3. Isolate the network path

Used targeted `dig` queries to test individual DNS
destinations.

Queries from the host to the Pi-hole container's LAN
address timed out, while queries to Unbound through
the internal Docker bridge network succeeded.

Docker network inspection confirmed macvlan networking.
The observed connectivity failure was consistent with
macvlan host isolation.

### 4. Test temporary remediation

Used `resolvectl` to temporarily assign the reachable
recursive resolver.

Successful DNS resolution and HTTPS connectivity
established that the alternative path was functional.

## Root Cause

The Ubuntu host retained obsolete DNS server assignments
following infrastructure migration.

Docker macvlan host isolation also constrained the
available remediation paths.

## Remediation

- Temporarily assigned a reachable internal DNS resolver.
- Verified DNS and HTTPS connectivity.
- Created a timestamped Netplan configuration backup.
- Updated persistent DNS server assignments.
- Validated configuration using `netplan generate`.
- Applied changes using `netplan try` with rollback protection.
- Preserved DHCP addressing and search-domain settings.

## Verification

| Test | Result |
|---|---|
| Host DNS resolution | Successful |
| DNS response status | NOERROR |
| Observed DNS query time | 12 ms |
| Ubuntu HTTPS endpoint | HTTP 200 |
| SSH management access | Retained |
| Server reboot | Not required |
| DNS container restart | Not required |

Separate DNSSEC tests confirmed authenticated responses
from Unbound and rejection of an invalid DNSSEC domain
through the client-facing resolver.

## Remaining Considerations

The restored host DNS path depends on the local Unbound
container and bypasses Pi-hole-managed filtering and
local DNS records.

Reboot persistence, independent DNS redundancy and
remaining infrastructure migration dependencies require
additional validation.

## Lessons Learned

1. Container health does not establish end-to-end availability.
2. Isolate DNS resolution paths before changing configurations.
3. Understand host-to-container networking restrictions.
4. Distinguish temporary and persistent resolver settings.
5. Back up configuration files before remediation.
6. Use rollback-protected network changes.
7. Verify application connectivity after restoring DNS.
8. Separate service restoration from architectural improvements.

## Technologies

- Proxmox VE
- Ubuntu Linux
- Docker bridge networking
- Docker macvlan
- Pi-hole
- Unbound
- DNSSEC
- Netplan
- systemd-resolved
- Linux network diagnostics

## Scope

This case study documents a real troubleshooting incident
in a personal infrastructure lab, performed hands-on
with AI-assisted technical guidance.

Internal IP addresses, host identifiers and sensitive
infrastructure configuration details have been
intentionally omitted.
