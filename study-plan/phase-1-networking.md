# Phase 1: Networking fundamentals

**Status:** Planned. Weeks 1 to 8.

## Topics

- OSI and TCP/IP models
- Subnetting: CIDR and VLSM
- DNS, DHCP, and NAT
- Switching, routing, and VLANs
- Firewalls and ports
- Wireshark and tcpdump

## Projects

I have not done any of these as curriculum projects. I started toward project 1 by writing up my home network in the homelab repo. I leave the box unchecked until I treat that write-up as the finished project.

1. I will map and document my own network.
2. I will capture DNS traffic to the AdGuard server in Wireshark. Filter: `udp.port == 53 || tcp.port == 853`.
3. I will do subnet drills, 10 a day for two weeks.
4. I will inspect a TCP handshake and a TLS session.

## Resources

- Professor Messer, Network+ N10-009 (free videos)
- Practical Networking subnetting series
- Cloudflare, "What is DNS?"
- Cisco Packet Tracer
- Wireshark guide
- TryHackMe Pre Security

## Related

I already run DNS at home, and I already broke it once. That incident is not a substitute for this phase: [homelab incident 01](https://github.com/mrgravityrune/homelab/blob/main/troubleshooting/incident-01-dns-bootstrap.md).
