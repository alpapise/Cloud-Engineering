# Day 02 — Linux Administration, Networking & Web Server Troubleshooting

**Date:** December 9, 2026  
**Target Certification:** AWS Solutions Architect Associate (SAA-C03)  
**Target Role:** Cloud Support Associate  
**Environment:** Kali Linux | UTM | ARM64

## Objectives

- Reinforce AWS infrastructure fundamentals.
- Understand Linux file permissions and user management.
- Develop application log analysis skills.
- Understand fundamental networking concepts.
- Deploy and troubleshoot a Linux web server.
- Apply Linux troubleshooting principles to AWS infrastructure.

## 1. AWS Knowledge Retention

Reviewed the following concepts:

- AWS Regions and Availability Zones
- EBS volumes and snapshot recovery
- Vertical and horizontal scaling
- EC2 instance families
- Application Load Balancers
- EC2 Auto Scaling
- High availability versus disaster recovery

**Retention assessment: 9/10 (90%)**

## 2. Linux File Permissions and User Management

Created a deployment script named `deploy.sh` and practiced modifying its permissions and ownership.

### Commands practiced

```bash
chmod u+x deploy.sh
chmod g+rw deploy.sh
stat -c '%a %A %n' deploy.sh
id
groups
sudo groupadd cloudteam
sudo usermod -aG cloudteam kali
sudo chgrp cloudteam deploy.sh
```

### Key findings

- Linux permissions are divided into owner, group and others.
- Read, write and execute permissions have numeric values of 4, 2 and 1, respectively.
- Permission mode `764` grants the owner full access, the group read/write access and others read-only access.
- File ownership and group membership determine which permissions apply to a user.
- Least privilege reduces unnecessary access to system resources.

## 3. Application Log Analysis

Created a simulated application log containing informational messages, warnings and errors.

### Commands studied

```bash
grep "ERROR" application.log
grep -c "ERROR" application.log
grep -n "ERROR" application.log
grep -i "database" application.log
grep -E "ERROR|WARNING" application.log
head -n 3 application.log
tail -n 5 application.log
tail -f application.log
```

### Findings

- Three error entries
- Two warning entries
- First error occurred at 08:10
- Database connectivity failures were the primary observed application issue.

### Lesson learned

Log entries provide evidence of application failures but do not necessarily establish the underlying root cause.

**Assessment: 6/10 (60%)**

## 4. Networking Fundamentals

Explored the network configuration of my Linux virtual machine.

| Component | Observed configuration |
|---|---|
| Network interface | eth0 |
| Private IPv4 address | 192.168.64.13 |
| Subnet | 192.168.64.0/24 |
| Default gateway | 192.168.64.1 |
| IP connectivity | Successful |
| DNS resolution | Successful |
| HTTP connectivity | 200 OK |

### Commands practiced

```bash
ip addr
ip route
ping -c 4 8.8.8.8
ping -c 4 google.com
curl -I https://example.com
ss -tuln
```

### Concepts learned

- IP addresses and network interfaces
- Subnets and CIDR notation
- Default gateways
- DNS resolution
- TCP and UDP
- Listening ports
- HTTP response codes
- Loopback and wildcard listening addresses

An important distinction is that `127.0.0.1` restricts a service to local loopback connections, while `0.0.0.0` allows a service to listen on all local IPv4 interfaces, subject to network and firewall configuration.

**Assessment: 3/5 (60%)**

## 5. Nginx Web Server Deployment

Successfully installed and deployed an Nginx web server on my Kali Linux virtual machine.

### Installation and verification

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
systemctl status nginx
ss -tuln
curl -I http://localhost
```

### Deployment results

| Component | Result |
|---|---|
| Web server | Nginx |
| Service status | Active |
| Listening port | TCP 80 |
| IPv4 listening address | 0.0.0.0 |
| IPv6 listening address | :: |
| HTTP response | 200 OK |
| Initial memory consumption | 4.9 MiB |
| Worker processes | 4 |

### Custom webpage deployment

Created a custom HTML webpage at:

`/var/www/html/cloud.html`

The webpage was successfully served by Nginx and returned HTTP 200 OK.

Verified file permissions of `644` and inspected requests in the Nginx access log.

```bash
sudo nano /var/www/html/cloud.html
ls -l /var/www/html/cloud.html
curl -I http://localhost/cloud.html
sudo tail -n 5 /var/log/nginx/access.log
sudo grep "cloud.html" /var/log/nginx/access.log
```

**Custom webpage deployment assessment: 6/6 (100%)**

## 6. Incident Management — INC-001

Performed a controlled service outage to practice diagnosing and recovering an unavailable web application.

### Simulated outage

```bash
sudo systemctl stop nginx
```

### Observed symptoms

- HTTP connection failure: curl error 7.
- Nginx service reported an inactive state.
- TCP port 80 was no longer listening.
- No observed CPU, memory or disk resource exhaustion.

### Diagnostic approach

Investigated the application, service, network and system resource layers.

```bash
curl -I http://localhost/cloud.html
systemctl is-active nginx
ss -tuln
top
free -h
df -h
```

### Root cause

The Nginx service had been deliberately stopped, preventing the web server from accepting HTTP connections.

### Resolution

```bash
sudo systemctl start nginx
```

### Recovery verification

```bash
systemctl is-active nginx
ss -tuln
curl -I http://localhost/cloud.html
sudo journalctl -u nginx -n 15 --no-pager
```

### Incident timeline

| Event | Time |
|---|---|
| Service stopped | 13:31:24 |
| Service restarted | 13:39:15 |
| Service interruption | 7 minutes, 51 seconds |
| Incident status | Resolved |

Confirmed that port 80 resumed listening and the custom webpage returned HTTP 200 OK.

**Practical incident assessment: 12/15 (80%)**

[Standalone incident report](../linux-labs/nginx-incident-001.md)

## 7. Applying Linux Troubleshooting to AWS

The Nginx outage demonstrated the risks of relying on a single web server.

A more resilient AWS architecture would include:

- EC2 instances distributed across multiple Availability Zones.
- An Application Load Balancer with health checks.
- An EC2 Auto Scaling group configured to replace unhealthy instances.
- CloudWatch monitoring and operational alarms.
- EBS snapshots for backup and disaster recovery.
- Least-privilege administrative access.

### Proposed architecture

```mermaid
flowchart TD
    U[Users] --> ALB[Application Load Balancer]
    ALB --> A[EC2 + Nginx - AZ A]
    ALB --> B[EC2 + Nginx - AZ B]

    subgraph ASG[EC2 Auto Scaling Group]
        A
        B
    end

    A --> CW[CloudWatch Monitoring]
    B --> CW
```

### Key distinction

High availability minimizes service interruptions through redundancy and automated recovery. Disaster recovery restores systems and data following failures.

EBS snapshots support disaster recovery but do not independently provide continuous application availability.

This AWS architecture is a proposed design and has not yet been deployed.

## 8. Assessment Results

| Assessment | Score |
|---|---:|
| AWS retention | 90% |
| Linux retention | 80% |
| Linux corrective assessment | 100% |
| Application log analysis | 60% |
| Networking fundamentals | 60% |
| Nginx custom webpage deployment | 100% |
| Incident troubleshooting | 80% |
| Cumulative retention | 72.5% |

**Cumulative assessment target:** 85%  
**Reported result:** Below target — additional reinforcement required.

## 9. Mistakes and Areas for Improvement

Today's assessments identified several gaps in my independent technical recall.

| Area | Correct understanding |
|---|---|
| Filesystem capacity | `df -h` measures filesystem capacity. |
| Directory storage | `du -sh` measures disk space consumed by a directory. |
| Memory availability | `free -h` measures RAM and swap. |
| EC2 Auto Scaling | Adjusts instance count rather than dynamically increasing individual instance resources. |
| Package management | `apt update` refreshes package information; `apt upgrade` upgrades installed packages. |
| Service management | Active and enabled represent different service states. |
| Log analysis | `grep -c` counts matching lines; `tail -n` displays the final specified number of lines. |
| Networking ports | Additional memorization and practical reinforcement required. |
| Recovery verification | Validate service, network and application functionality independently. |

[Linux command reference](../study-notes/linux-command-cheat-sheet.md)

## 10. Day 3 Objectives

- [ ] Complete closed-book retention exercises.
- [ ] Reinforce Linux resource diagnostic commands.
- [ ] Memorize common networking ports and services.
- [ ] Practice service administration commands.
- [ ] Improve log analysis command recall.
- [ ] Complete another independent troubleshooting lab.
- [ ] Continue AWS theory and Cloud Quest.
- [ ] Achieve at least 85% on the next retention assessment.

## Personal Reflection

Day 2 represented a transition from learning individual Linux commands to applying them in a practical environment.

I successfully deployed a web server, hosted a custom webpage, analyzed application logs and recovered from a simulated service outage.

Although I completed the practical objectives, my cumulative assessment revealed gaps in technical retention. I demonstrated stronger applied troubleshooting skills than independent command recall.

My next priority is to reinforce these fundamentals before progressing to more complex infrastructure. The objective is not simply to earn an AWS certification, but to develop the technical competency required to diagnose, operate and support real cloud environments.

---

**Day 2 Status:** Practical objectives completed; retention reinforcement required.

**Total AWS infrastructure cost:** $0 — practical labs performed locally.

## Lab evidence

### 1. Linux permissions and ownership
![Linux permissions and ownership](../assets/day-02/linux-permissions.png)

### 2. Network diagnostics
![Network diagnostics](../assets/day-02/network-diagnostics.png)

### 3. Nginx deployment and service status
![Nginx deployment](../assets/day-02/nginx-deployment.png)

### 4. Nginx access log verification
![Nginx access logs](../assets/day-02/nginx-access-logs.png)

### 5. Nginx incident and recovery timeline
![Nginx incident recovery](../assets/day-02/nginx-incident-recovery.png)

### 6. Custom web page
![Custom web page](../assets/day-02/custom-webpage.png)
