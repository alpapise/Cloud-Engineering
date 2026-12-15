# Day 4 — Subnetting, routing and Linux review

December 14, 2026. This entry labels the current session Day 4 to distinguish it from the earlier Day 3 packet capture and SSH work.

## Work completed
- Applied my Sequential Formula Method to IPv4 subnetting. Independently solved 192.168.5.147/27 within a /24 parent.
- Completed five Cisco Packet Tracer exercises covering local connectivity, subnet isolation, restoring connectivity, routing between subnets and interpreting connected/local routes.
- Independently configured the second router interface after a guided demonstration on the first.
- Reviewed Linux network interfaces, default routes, listening sockets, HTTP responses and outbound DNS/connectivity.
- Practiced AWS architecture and incident reasoning through hypothetical scenarios, not deployed AWS resources.

## Linux verification

| Command | Observed evidence |
|---|---|
| ip addr | Active eth0 with IPv4 /24 |
| ip route | Default gateway via eth0 |
| ip route get 8.8.8.8 | Selected default route |
| systemctl status nginx | Active and enabled |
| ss -tulnp | TCP port 80 listening on all IPv4 interfaces |
| curl -I http://localhost | HTTP 200 |
| ping -c 4 8.8.8.8 | No packet loss |
| ping -c 4 google.com | No packet loss |
| dig google.com | NOERROR |

Local HTTP success does not prove remote access. Outbound DNS and ICMP tests do not establish inbound HTTP reachability. Check the affected hostname, inbound security group, subnet ACL, host firewall and return path as appropriate.

## Lessons from assessment
- A full root filesystem is a likely cause of application failure, not proof. Use df -h and targeted du commands before remediation.
- Horizontal scaling adds instances; vertical scaling increases individual instance capacity.
- One ALB spanning multiple AZs and an EC2 Auto Scaling group can distribute load, add or remove capacity and route to healthy targets, assuming sufficient capacity and resilient dependencies.
- Initial AWS architecture scenario confused vertical and horizontal scaling; immediate reassessment correctly identified horizontal scaling, scale-out and AZ failover. Retention remains to be tested later.

## References
- [Networking labs NET-001–005](../networking-labs/net-001-005.md)
- [Sequential Formula Method](../study-notes/sequential-formula-method.md)

## Evidence and limitations
This is a learning journal drafted with AI assistance from observed lab outputs and learner responses. Initial router configuration was guided; second interface and final subnet calculation were independently completed. Packet Tracer project files and screenshots are not attached to this entry. No real AWS deployment or production outage is claimed. NAT and AWS VPC practice remain pending.
