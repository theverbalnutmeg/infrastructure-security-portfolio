# ADR 002: Tailscale Mesh VPN vs. Perimeter Port Forwarding

* **Status:** Accepted
* **Scope:** Remote administration and private service access across `Atlas`, Raspberry Pi DNS nodes, and mobile/desktop endpoints
* **Related Case Study:** [Case Study 01: Network Segmentation & Zero-Trust DNS](../case-studies/01-network-segmentation-and-dns/README.md)

## Context
Self-hosted infrastructure requires reliable remote access for SSH administration, Vaultwarden password management, and media streaming (Navidrome, Music Assistant, Jellyfin) while away from the home LAN. The architectural choice was whether to expose services via **perimeter port forwarding** (with a reverse proxy and fail2ban) on the GL.iNet Flint 2 router, or broker all remote access through **Tailscale**, a WireGuard-based zero-trust mesh VPN.
* **Attack Surface:** Any open WAN port is continuously probed by automated scanners, credential-stuffing bots, and zero-day exploit campaigns.
* **User Base:** Access is strictly limited to trusted personal and household devices—no anonymous public internet traffic is required.
* **Operational Overhead:** Maintaining TLS certificates, reverse-proxy hardening, and intrusion-prevention rules adds ongoing maintenance risk.

## Decision
Deploy **Tailscale** across core infrastructure nodes and client endpoints to enforce identity-authenticated, peer-to-peer WireGuard tunnels with **zero inbound WAN ports** opened on the perimeter firewall.

## Options Considered
| Evaluation Criteria | Option A: Tailscale Mesh VPN *(Selected)* | Option B: Port Forwarding + Reverse Proxy |
| :--- | :--- | :--- |
| **External Attack Surface** | **Zero open WAN ports.** Invisible to external port scans and automated bots. | **High.** Publicly exposed ports (e.g., 443, 22) require constant patching and WAF/fail2ban tuning. |
| **Authentication Layer** | **Identity-first.** Requires SSO/device authorization before packets ever reach internal services. | **Application-layer only.** Relies entirely on each individual app's login screen to withstand brute force. |
| **NAT & Dynamic IP Handling** | **Automatic.** NAT traversal and MagicDNS work seamlessly behind ISP routers or roaming cellular networks. | **Manual.** Requires Dynamic DNS (DDNS), port-forward rules, and reverse-proxy routing configs. |
| **Encryption & Performance** | **Direct WireGuard P2P.** End-to-end encrypted tunnels; coordination server never inspects payload traffic. | **TLS at proxy.** Requires managing ACME/Let's Encrypt renewals and proxy TLS ciphers. |
| **Third-Party Dependency** | **Moderate.** Relies on Tailscale's coordination control plane for key exchange and peer discovery. | **Low.** Fully self-contained on the local router and server (aside from DNS/CA). |

## Rationale
1. **Defense in Depth & Least Exposure:** Because no external public users need access to `Atlas` or administrative interfaces, exposing ports to the public internet introduces unnecessary risk. Tailscale's NAT traversal establishes direct encrypted WireGuard tunnels without opening a single inbound firewall rule on the Flint 2.
2. **Pre-Authentication Before Service Access:** Even if a self-hosted web application has an unpatched authentication vulnerability, an external attacker cannot reach the login endpoint without first compromising an authorized Tailnet identity and device.
3. **Reduced Operational Toil:** Automated key rotation, MagicDNS, and seamless roaming across Wi-Fi and cellular networks eliminate DDNS breakage and reverse-proxy maintenance.

## Consequences
### Positive
* **Hardened Perimeter:** External WAN port scans return zero open administrative or application ports.
* **Granular Access Control:** Tailscale ACLs and device approval enforce least privilege across endpoints without complex firewall rule sprawl.
* **Consistent Remote Experience:** Mobile and laptop clients reach `Atlas` services identically on or off the home network.

### Accepted Trade-Offs & Mitigations
* **Client Software Required:** Every remote device must install and authenticate the Tailscale client. Acceptable because the user base is strictly known, managed personal devices.
* **Control Plane Dependency:** Tailscale's control plane coordinates public-key exchange (though payload traffic stays peer-to-peer). Mitigated by enforcing strong MFA on the identity provider, auditing authorized devices, and retaining the option to migrate to a self-hosted Headscale coordination server.
