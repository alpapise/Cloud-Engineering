# Day 1 — AWS & Linux Fundamentals
**December 7, 2026**

Today marks the beginning of my journey toward becoming a cloud engineer and earning the AWS Solutions Architect Associate (SAA-C03) certification.

## AWS Cloud Quest
Completed three hands-on assignments:
- **Cloud Computing Essentials:** S3, static website hosting and bucket policies.
- **Cloud First Steps:** EC2 deployment, EBS storage and Multi-AZ architecture.
- **Computing Solutions:** EC2 instance types, vertical scaling, instance metadata and Session Manager.

## Linux Administration
Used Kali Linux in a UTM virtual machine to practice:
- System identification and resource monitoring.
- CPU, memory and disk utilization analysis.
- Process identification and management.
- Directory size analysis and command piping.

## Hands-on Troubleshooting
Simulated a CPU-intensive workload, identified the responsible process using `top`, and analyzed its impact on overall system performance. Also investigated filesystem utilization using `df`, `du` and `sort`.

## Key Takeaways
- Understand the root cause before scaling infrastructure.
- High availability and data recovery are distinct architectural considerations.
- EBS volumes are Availability Zone specific.
- RPO and RTO are critical to disaster recovery planning.
- Effective troubleshooting follows four steps: **Identify → Investigate → Resolve → Verify.**

## Next Steps
- Linux permissions and ownership.
- Application log analysis.
- Networking and SSH.
- Continued AWS architecture training.


1. Add to learning-journal/day-01.md (below your existing sections):

markdown
## Commands and results

### CPU incident
```bash
yes > /dev/null &      # start a CPU-heavy background process
top                    # find the process by CPU use
kill 9989              # stop it after confirming what it was
```
| Moment | Overall CPU |
| --- | --- |
| Before | 4.4% |
| During | 25.7% (process 9989 at 99.7%) |

One single-threaded process can use nearly 100% of one core, but on 4 vCPUs that is about 25% of the whole system. Before killing an unfamiliar process or upgrading a server, find out what the process is and why it is running.

### Disk usage
```bash
df -h /                          # root filesystem: 58% used
du -sh ~                         # total size of my home directory
du -h --max-depth=1 | sort -hr   # largest directories first
```
Biggest items in my home directory: `.cache` (52 MiB) and `.mozilla` (28 MiB).

## What I got wrong, and how I fixed it
- Scored 2/12 on my first Linux diagnostic, with two questions left blank.
- Mixed up closely related ideas. The corrected versions:

| Confusion | Correct version |
| --- | --- |
| Disk used vs. disk available | `df` shows used and available space; `du` shows how much a directory takes |
| Backup vs. replication | A backup is a point-in-time copy; replication keeps a second copy continuously in sync |
| One CPU vs. whole system | 100% of one core on a 4-core machine is about 25% overall |

- I wrote a `du` command incorrectly, found the syntax error and fixed it myself.

## Still to do
- [ ] Confirm process 9989 is stopped
- [ ] Log analysis lab (`grep`, `head`, `tail`)
- [ ] `chmod` and file permissions

## Reflection
[One or two sentences in your own words: what surprised you today, and which Cloud Quest lab taught you the most?]

2. Create README.md in the repo root:

markdown
# Cloud Engineering

My daily journal and projects on the way to becoming a cloud engineer. Target: AWS Certified Solutions Architect Associate (SAA-C03), exam date March 27, 2027.

## Target role
[Job title you chose, e.g. Cloud Support Associate]

## Projects
| Project | Status | Target |
| --- | --- | --- |
| 1. Cloud Resume Challenge | Not started | Feb 6, 2027 |
| 2. Resilient web app with Terraform | Not started | Feb 27, 2027 |
| 3. Automated cloud security response | Not started | Mar 13, 2027 |

## Learning journal
- [Day 1: AWS and Linux fundamentals](learning-journal/day-01.md)

## Rules I follow
- No credentials, account IDs or private keys in this repo.
- Each project gets a diagram, a cost estimate and a write-up of what broke.

3. Create .gitignore in the repo root:

gitignore
# Secrets and credentials
.env
*.pem
*.key
credentials
.aws/

# Terraform (for Project 2)
.terraform/
*.tfstate
*.tfstate.*
*.tfvars

# System files
.DS_Store

Check before committing: run git status and read what's staged. Never commit a screenshot that shows an AWS account ID or access key.

**Certification target:** March 27, 2027.

The goal is not simply to pass an exam, but to develop the practical skills required to build, manage and troubleshoot reliable cloud infrastructure.
