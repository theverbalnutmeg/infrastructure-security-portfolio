# Case Study 01: Network Segmentation & Zero-Trust DNS Architecture

## Executive Summary

**Objective:** Redesign a flat residential network into a segmented, defense-in-depth architecture that isolates untrusted IoT devices, eliminates third-party DNS telemetry, and removes inbound WAN attack surfaces.  
**Scope:** Perimeter routing, Layer 2/3 network segmentation, high-availability recursive DNS, and zero-trust remote access.  
**Outcome:** Reduced lateral movement risk by isolating IoT endpoints from core compute assets, achieved 100% local recursive DNS resolution with hardware redundancy, and eliminated public-facing administrative ports via mesh VPN.

---

## Risk & Operational Drivers

Before this redesign, all endpoints—workstations, self-hosted servers, and third-party IoT devices—shared a single flat broadcast domain relying on ISP-managed routing and upstream DNS. This introduced four core risks:

1. **Lateral Movement from IoT Endpoints:** Consumer IoT devices (cameras, smart lighting, media streamers) frequently run unpatched firmware. On a flat network, a single compromised IoT device has direct Layer 2/3 reachability to primary workstations and storage servers.
2. **Perimeter Double-NAT & Limited Firewall Control:** Relying on an ISP gateway for routing limited granular firewall policy enforcement and subnet isolation.
3. **DNS Privacy & Single Point of Failure:** Forwarding DNS queries to ISP or public resolvers exposes network metadata, while running a single local DNS server creates a hard outage if that node reboots or fails.
4. **Exposed WAN Attack Surface:** Traditional remote access via router port forwarding exposes SSH and web management interfaces to automated internet scanning and credential-stuffing attacks.

---

## Network & Security Architecture

```mermaid
graph TD
    Internet((Internet)) --> Gateway[AT&T Fiber Gateway<br/>IP Passthrough Mode]
    Gateway --> Router[GL.iNet Flint 2<br/>Primary Firewall & DHCP]
    Router --> Switch[TL-SG108E Managed Switch]

    subgraph Trusted Zone
        Switch --> LAN[Primary LAN / 5GHz]
        LAN --> Compute[Atlas Server & Workstations]
    end

    subgraph Untrusted Zone
        Switch --> IoT[Isolated IoT Subnet / 2.4GHz]
        IoT --> Devices[Smart Home & Security Cameras]
    end

    subgraph High-Availability DNS
        LAN --> DNS1[Primary DNS<br/>Pi-hole v6 + Unbound<br/>Raspberry Pi 5]
        LAN --> DNS2[Secondary DNS<br/>Pi-hole v6 + Unbound<br/>Raspberry Pi 3B]
        DNS1 -.-> Root((Root DNS Servers<br/>DNSSEC Validated))
        DNS2 -.-> Root
    end

    subgraph Zero-Trust Remote Access
        Remote[Remote Endpoints] -->|Encrypted Mesh| Tailscale[Tailscale VPN]
        Tailscale -.-> Compute
    end

    IoT -.-x|Blocked by Firewall| LAN
```

---

## Implementation & Security Controls

| Control Domain | Implementation | Security & Program Impact |
| :--- | :--- | :--- |
| **Perimeter Hardening** | Configured the AT&T Fiber gateway in **IP Passthrough** mode, delegating all routing, NAT, and stateful firewall enforcement to the **GL.iNet Flint 2**. | Eliminated double-NAT complexity and centralized perimeter policy management on hardware supporting granular firewall rules. |
| **Network Segmentation** | Deployed a **TL-SG108E managed switch** and router-level subnet isolation to separate trusted workstations/servers from the **IoT subnet**. | Enforced **blast-radius containment**; untrusted IoT devices retain internet access where required but cannot initiate connections to internal compute or storage. |
| **Recursive DNS & Filtering** | Deployed **Pi-hole v6** paired with **Unbound** (local recursive resolver) across two independent hardware nodes (**Raspberry Pi 5** primary, **Raspberry Pi 3B** secondary). | Eliminated upstream DNS logging, enforced network-wide domain-level blocking of telemetry/malicious domains, and removed DNS as a single point of failure. |
| **Zero-Trust Remote Access** | Implemented **Tailscale** mesh networking for remote administration and private service access instead of opening inbound WAN ports. | Maintained a zero-exposed-port perimeter for administrative interfaces (SSH, Docker management, ZFS storage), reducing external attack surface. |

---

## Key Architecture Decisions

* **Zero Inbound Management Ports:** Rather than exposing reverse proxies or SSH on the WAN interface with fail2ban, all remote administrative access is brokered through Tailscale's WireGuard-based mesh *(detailed in [ADR 002](../../adrs/002-tailscale-zero-trust-vs-port-forwarding.md))*.
* **Dedicated Hardware for Core Network Services:** DNS and network infrastructure run on dedicated low-power Raspberry Pi nodes rather than as containers on the primary `Atlas` server. This ensures network resolution stays online even during server maintenance, ZFS scrubs, or hardware reboots.

---

## Verification & Validation

To confirm operational readiness before closing the project, the following validation checks were executed:

* **Segmentation Verification:** Tested ICMP and TCP reachability from an endpoint on the IoT subnet to the primary LAN and `Atlas` server; confirmed all cross-subnet initiation attempts were dropped by firewall policy.
* **DNS Failover Testing:** Intentionally took the primary DNS node (Raspberry Pi 5) offline and verified that client workstations seamlessly resolved external and local domains via the secondary node (Raspberry Pi 3B) with zero user-facing downtime.
* **DNSSEC & Leak Validation:** Confirmed via `dig` queries that Unbound resolves directly against root servers with DNSSEC validation active and no queries leaking to ISP resolvers.
* **Perimeter Audit:** Verified zero open administrative ports on the WAN IP from an external network while confirming authenticated remote SSH and service access remained functional over Tailscale.
