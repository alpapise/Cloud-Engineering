# INC-001 — Nginx Service Outage and Recovery

**Date:** December 9, 2026  
**Environment:** Kali Linux (UTM VM)  
**Type:** Controlled lab simulation  
**Status:** Resolved

## Symptoms and investigation

The webpage became unavailable after a deliberate service shutdown. curl reported error 7, Nginx was inactive, and TCP port 80 was no longer listening. No resource exhaustion was reported.

| Command | Purpose |
|---|---|
| `curl -I http://localhost/cloud.html` | Test HTTP response |
| `systemctl is-active nginx` | Check service state |
| `ss -tuln` | Inspect listening sockets |
| `top` | Inspect CPU usage |
| `free -h` | Inspect memory |
| `df -h` | Inspect filesystem capacity |
| `sudo journalctl -u nginx -n 15 --no-pager` | Inspect service history |

## Root cause and resolution

Nginx was deliberately stopped. The service was restored using:

```bash
sudo systemctl start nginx
```

## Timeline

| Event | Local time |
|---|---|
| Service stopped | 13:31:24 |
| Service restarted | 13:39:15 |
| Service interruption | 7m 51s |

The systemd journal confirms both service events. Subsequent checks confirmed active service, TCP port 80 listening, and HTTP 200 OK for the custom webpage.

## Lessons and preventive measures

Verify recovery at the service, network and application levels. Restrict administrative privileges, monitor service health, and use backups for recovery. In a proposed AWS deployment, redundant EC2 instances across Availability Zones, an Application Load Balancer and Auto Scaling with appropriate health checks would reduce single-instance failure impact. EBS snapshots alone do not provide high availability.

[Day 2 learning journal](../learning-journal/day-02.md)
