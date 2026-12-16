# NET-006 — NAT overload (PAT)

**Lab date:** December 15, 2026  
**Environment:** Cisco Packet Tracer, Cisco 1941 router, 2960 switch, two PCs and Server-PT.  
**Status:** Translation verified; final post-PAT configuration/project save not yet independently confirmed.

## Objective

Configure Port Address Translation (PAT), verify that two private IPv4 hosts share the router's outside address, and distinguish routing success from translation success.

## Topology

```mermaid
flowchart TD
 P0["PC0: 192.168.1.15/24"] --- SW["2960 Switch0"]
 P1["PC1: 192.168.1.20/24"] --- SW
 SW --- R["1941 Router0<br/>G0/0: 192.168.1.1/24<br/>G0/1: 203.0.113.5/24"]
 R --- S["Server0: 203.0.113.10/24"]
```

| Device | IPv4 address | Default gateway |
|---|---|---|
| PC0 | 192.168.1.15/24 | 192.168.1.1 |
| PC1 | 192.168.1.20/24 | 192.168.1.1 |
| Router G0/0 | 192.168.1.1/24 | — |
| Router G0/1 | 203.0.113.5/24 | — |
| Server0 | 203.0.113.10/24 | 203.0.113.5 |

203.0.113.0/24 is reserved for documentation. This lab simulates an external network, not the real Internet.

## Baseline routing

Both router interfaces were verified up/up. The router had directly connected routes for both /24 networks; no default route was necessary for these destinations. Initially PC0 could not reach Server0. The cause was a duplicate IP on the switch VLAN 1 interface, not missing NAT. See [NET-INC-001](net-inc-001-duplicate-ip.md).

After removing the duplicate address and refreshing ARP, PC0 received four of four ICMP replies (TTL 127, 0–1 ms) before NAT was configured. This demonstrates that routing between these simulated networks does not require NAT.

## PAT configuration

```text
configure terminal
interface gigabitEthernet0/0
 ip nat inside
exit
interface gigabitEthernet0/1
 ip nat outside
exit
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
```

The standard ACL selects inside source addresses for NAT; it is not applied to an interface as a packet-filtering ACL. The wildcard mask is 255.255.255.255 minus the subnet mask (per octet). The overload rule uses the outside interface address for multiple flows.

## Configuration troubleshooting

Initially both PCs could ping the server but the translation table was empty. NAT statistics showed zero translations, zero hits, 16 misses, zero expired translations, correct inside/outside interfaces and no dynamic mappings. The command below showed only the interface declarations, confirming that the overload rule was absent.

```text
show running-config | include ip nat
```

Re-entered the PAT rule and verified all three NAT lines in the running configuration. The reason the original rule was absent was not established.

## Functional verification

After generating ICMP traffic from both PCs, the translation table contained eight entries. These are representative rows transcribed from the actual final output:

```text
Pro  Inside global   Inside local       Outside local    Outside global
icmp 203.0.113.5:10   192.168.1.15:10    203.0.113.10:10  203.0.113.10:10
icmp 203.0.113.5:5    192.168.1.20:5     203.0.113.10:5   203.0.113.10:5
```

| Host | Inside local | Inside global | Observed ICMP identifiers |
|---|---|---|---|
| PC0 | 192.168.1.15 | 203.0.113.5 | 9–12 |
| PC1 | 192.168.1.20 | 203.0.113.5 | 5–8 |

Both hosts share the translated IPv4 address. ICMP uses identifiers, not TCP/UDP ports. Return traffic is mapped back to the original inside host. TCP and UDP PAT use transport-layer port numbers.

## Verification commands

- show ip interface brief
- show ip route
- show access-lists
- show ip nat statistics
- show running-config | include ip nat
- show ip nat translations

## Lessons and limitations

- Routing provides the path; NAT translates addresses; security controls govern permissions.
- Successful pings alone do not prove NAT is active.
- Verify intended configuration and actual runtime behavior separately.
- Topology and router interface configuration were independently executed from the assigned addressing plan. Incident diagnosis, PAT configuration and troubleshooting were guided.
- This is a simulated lab, not a deployed AWS NAT gateway or production network. The Packet Tracer file and screenshots have not yet been uploaded. Final save after PAT is pending confirmation.
