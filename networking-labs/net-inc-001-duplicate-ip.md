# NET-INC-001 — Duplicate IPv4 address and incorrect ARP mapping

**Lab date:** December 15, 2026  
**Environment:** Cisco Packet Tracer, NET-006  
**Status:** Resolved and recovery verified  
**Exercise type:** Unexpected configuration fault; guided investigation.

## Symptom

PC0 (192.168.1.15/24) could not reach Server0 (203.0.113.10/24). The initial PC0-to-gateway ping returned 3/4 replies, but PC0-to-server returned 0/4. Router-to-server returned 4/5. Initial timeouts may have reflected ARP resolution; this was not independently proven.

## Investigation

| Diagnostic | Evidence | Interpretation |
|---|---|---|
| Visual topology and show ip interface brief | Links green; router G0/0 and G0/1 up/up | Physical links operational |
| Server IP configuration and PC0 ipconfig | Addresses, masks and gateways matched plan | Endpoint IPv4 configuration correct |
| show ip route | Both /24 networks directly connected | No missing destination route |
| Simulation mode, ICMP PDU at Switch0 | Correct source/destination IPs; destination MAC 0001.424B.1841; switch treats frame as addressed to its VLAN interface | Incorrect next-hop delivery suspected |
| show interfaces gigabitEthernet0/0 on router | Router MAC 0060.5C3E.7201 | Does not match frame destination |
| arp -a on PC0 | 192.168.1.1 mapped dynamically to 0001.424B.1841 | Incorrect gateway mapping confirmed |
| PC0 power cycle, empty ARP cache verified, retry | Same wrong mapping relearned; 100% packet loss | Stale cache alone insufficient to explain fault |
| show interface vlan 1 on switch | 192.168.1.1/24, MAC 0001.424B.1841, up/up | Duplicate IPv4 address confirmed |

## Root cause

Router G0/0 and Switch0 VLAN 1 both used 192.168.1.1/24. PC0 learned the switch VLAN interface MAC instead of the router MAC. The switch received frames intended for the remote server as local traffic. The origin of the duplicate assignment was not established; no malicious activity is implied.

A successful ping to the gateway IP did not prove that the intended router answered.

## Remediation

The lab did not require a switch management IP, so the conflicting address was removed from the switch VLAN interface.

```text
configure terminal
interface vlan 1
 no ip address
end
show ip interface vlan 1
```

Verification showed Internet protocol processing disabled on VLAN 1; Layer 2 switching remained available. PC0 initially retained the incorrect mapping. The PC was power-cycled and its empty ARP cache was verified before generating new traffic. The simulated PC did not accept the attempted arp deletion command.

## Recovery evidence

```text
PC0> arp -a
No ARP Entries Found

PC0> ping 203.0.113.10
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
TTL=127 on all replies

PC0> arp -a
192.168.1.1    0060.5c3e.7201    dynamic
```

| Metric | Before | After |
|---|---|---|
| End-to-end packet loss | 100% (4/4 lost) | 0% (4/4 received) |
| Gateway ARP mapping | Switch MAC | Router MAC |

Recovery was verified before NAT was configured.

## Prevention

Maintain an IP addressing inventory, use unique management addresses where required, verify IP-to-MAC mappings, and check actual running configuration after changes. In production, assess management access dependencies before removing a switch management address.

## Reflection

I independently recognized the need to isolate router-to-server connectivity and investigate the server return path. Subsequent diagnostic selection and corrective commands were guided. I executed the tests and observed the actual recovery. The experience reinforced the difference between Layer 2 delivery, Layer 3 routing and NAT.

This report is AI-assisted documentation of a simulated lab with observed evidence, not a claim of independent production incident response. Original screenshots are not yet attached.
