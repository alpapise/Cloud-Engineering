# Day 5 — NAT, PAT and network incident response

**Date:** December 15, 2026

## Completed work

- Watched Jeremy's IT Lab NAT Part 1 and explained source address translation and reverse translation in my own words.
- Built a two-PC, switch, router and external-server topology in Cisco Packet Tracer.
- Independently configured both router interfaces using the assigned IP plan.
- Investigated an unexpected duplicate IPv4 address conflict using interface status, routing tables, PDU inspection and ARP.
- Removed the conflicting switch management IP, refreshed PC0's ARP cache and verified four successful replies with the correct gateway MAC.
- Configured NAT inside/outside interfaces, a standard ACL with a wildcard mask and an overload rule with guidance.
- Investigated an empty NAT table, verified the missing overload rule and reapplied it.
- Observed eight ICMP translations across two private hosts sharing 203.0.113.5.

## Practical evidence

| Lab | Result |
|---|---|
| [NET-006 — NAT/PAT](../networking-labs/net-006-nat.md) | Translation verified for both hosts |
| [NET-INC-001 — Duplicate IP](../networking-labs/net-inc-001-duplicate-ip.md) | Resolved; 100% to 0% packet loss |
| PAT rule troubleshooting | Missing configuration identified; translation verified after correction |

## Key learning

Initially I predicted that a ping between the two networks would fail without NAT. The restored baseline demonstrated that routing alone was sufficient in this simulated topology. NAT is needed for ordinary private IPv4 Internet access through a translation mechanism, not for every inter-subnet connection.

I learned that a correct route and an active interface do not prove correct Ethernet delivery. I also learned that an apparently successful command must be checked against the running configuration and functional evidence.

## Independence and accountability

Topology and router interface addressing were independently executed from a provided plan. Packet-level investigation, remediation and PAT commands were guided. No formal independent assessment score was assigned. Actual total study duration was not tracked, and screenshots and the .pkt file are not yet uploaded. The final save after configuring PAT has not yet been confirmed.

## Next session

- INC-008 — Linux service configuration failure: video introduction, journalctl, nginx configuration testing, error logs and recovery verification.
- AWS VPC routing and NAT gateway application remain pending.
- Save final NET-006 configuration and project if not already saved; upload selected screenshots and the .pkt file.

The Linux lab is deferred, not counted as completed. This journal is AI-assisted documentation from the actual session.
