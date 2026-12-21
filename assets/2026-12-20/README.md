# December 20, 2026 — lab evidence

Add your original screenshots to this folder using the names below. Do not create simulated evidence for unavailable screenshots. Crop or redact account IDs, public/client IPs, resource identifiers, usernames, credentials and key material before uploading.

| Filename | What it should demonstrate |
| --- | --- |
| vpc-topology.png | VPC resource map, public/private subnets, route tables and IGW |
| public-route-table.png | Active local and internet gateway routes |
| security-group-rules.png | HTTP, SSH ingress and outbound settings with sensitive values redacted |
| network-acl.png | Inbound and outbound default ACL rules |
| ssh-timeout.png | TCP connection failure before VPN was disabled |
| nginx-verification.png | Active service, TCP listening ports and local HTTP 200 |
| browser-http-success.png | Nginx public page (redact address) |
| ebs-cleanup.png | Instance termination / volume verification, if captured |

Two redacted screenshots have been added:

- [Nginx public webpage](browser-http-success.png) — external browser access demonstrated.
- [EC2 running-instance list](ec2-no-running-instances.png) — no matching running instances in Ohio; the prior instance ID is no longer found. This does not independently prove EBS deletion or full resource cleanup.

Remaining screenshots are pending; only include those actually captured. No need to recreate deleted resources merely to obtain a screenshot. The journal documents the outcomes separately.
