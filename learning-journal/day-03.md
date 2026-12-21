# Day 3 — Packet Tracer and networking diagnostics

**Date:** December 13, 2026  
**Documentation:** Retrospective entry reconstructed December 20 from the original study guide, prior session records and the Day 4 journal.

## Confirmed progress

- Began the Day 3 networking lesson and incorporated Cisco Packet Tracer.
- Worked on NET-001, a two-PC local network with a Layer 2 switch. The initial ping attempt was reported as 100% packet loss after an interruption.
- Began troubleshooting rather than assuming the network was working. The Day 4 journal retrospectively identifies Day 3 as earlier packet-capture and SSH work; exact commands executed and packet-capture results for Day 3 are unavailable.
- In the December 20 review, recalled a TCP packet simulation as helpful for understanding network behavior. Its exact date, captured packet sequence and result could not be independently recovered.

## Study guide and concepts

The planned NET-001 exercise used a same-subnet baseline, followed by moving a PC into a different subnet and restoring the original configuration. It called for observing ARP and ICMP in simulation mode and validating connectivity. These steps are the planned methodology, not a claim that every step succeeded on Day 3.

Linux diagnostic commands covered in the study guide:

```bash
ip addr
ip route
ip route get 8.8.8.8
ip neigh
ping -c 4 8.8.8.8
dig example.com
cat /etc/resolv.conf
curl -I https://example.com
ss -tuln
sudo tcpdump -i eth0 -nn -e icmp
```

SSH key authentication, least privilege and configuration scope were retention topics. No separate SSH login outcome or TCP handshake capture is claimed for Day 3.

## Follow-up and verified completion

Day 4 subsequently documented completion of NET-001–005, including local connectivity, subnet isolation, restoration, inter-subnet routing and route interpretation. Those verified results and existing screenshots remain with their original entries rather than being duplicated here.

- [Day 4 journal](day-04.md)
- [NET-001–005 lab reports](../networking-labs/net-001-005.md)

## Assessment and limitations

No Day 3 quiz score, study duration, or additional screenshot/project file was recovered. The initial failed ping is an observation, not an established root cause. This retrospective fills a missing journal entry without claiming independent packet capture, successful SSH, or additional lab completion that cannot be verified. Separate study activity on December 16–19 remains unconfirmed.
