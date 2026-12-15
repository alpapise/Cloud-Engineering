# Sequential Formula Method (SFM) — IPv4 subnetting

A repeatable calculation sequence developed during my networking studies. Example: 192.168.5.147/27, parent 192.168.5.0/24.

| Step | Calculation | Result |
|---|---|---|
| 1 | Convert prefix to mask | 255.255.255.224 |
| 2 | Block size in partial octet = 256 - 224 | 32 |
| 3 | Network bits | 27 |
| 4 | Host bits = 32 - 27 | 5 |
| 5 | Total addresses = 2^5 | 32 |
| 6 | Conventional usable addresses = 32 - 2 | 30 |
| 7 | Number of child subnets = 2^(27-24) | 8 |
| 8 | List last-octet boundaries | 0–31, 32–63, 64–95, 96–127, 128–159, 160–191, 192–223, 224–255 |
| 9 | Select range containing 147 | 128–159 |
| 10 | Network address | 192.168.5.128 |
| 11 | Broadcast = network + total addresses - 1 | 192.168.5.159 |
| 12 | First usable = network + 1 | 192.168.5.129 |
| 13 | Last usable = broadcast - 1 | 192.168.5.158 |
| 14 | Verify last - first + 1 | 30 |

This example was independently completed correctly after guided practice.

## Rules and limitations
- The partial-octet increment is not always the total number of addresses; use 2^(32-prefix) for address count.
- For ranges spanning octets, perform address arithmetic using the full 32-bit address.
- The conventional minus-two formula applies to ordinary broadcast subnets /30 or shorter. /31 point-to-point links and /32 host routes are special cases.
- Standard AWS IPv4 subnets reserve five addresses, so a /27 has 27 assignable addresses; AWS does not support broadcast within a VPC.
- A matching subnet mask alone does not mean two hosts share a subnet. Compare network addresses.
- Divide a parent only into aligned child networks with longer prefixes.

## Application
In Packet Tracer, 192.168.1.10/28 belongs to 192.168.1.0/28 and 192.168.1.20/28 belongs to 192.168.1.16/28. Router interfaces at .1 and .17 provide the local gateways. See [lab report](../networking-labs/net-001-005.md).
