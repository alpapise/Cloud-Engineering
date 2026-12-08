# Day 1: AWS & Linux Fundamentals

December 7, 2026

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
- I wrote a `du` command incorrectly, found the syntax error and fixed it myself.
- Mixed up closely related ideas. The corrected versions:

| Confusion | Correct version |
| --- | --- |
| Disk used vs. disk available | `df` shows used and available space; `du` shows how much a directory takes |
| Backup vs. replication | A backup is a point-in-time copy; replication keeps a second copy continuously in sync |
| One CPU vs. whole system | 100% of one core on a 4-core machine is about 25% overall |

## Key Takeaways

- Understand the root cause before scaling infrastructure.
- High availability and data recovery are distinct architectural considerations.
- EBS volumes are Availability Zone specific.
- RPO and RTO are critical to disaster recovery planning.
- Effective troubleshooting follows four steps: Identify → Investigate → Resolve → Verify.

## Reflection

Getting re-acclimated  to the the Linux CLI was quite humbling but very satisfying when you get it right
## Next Steps

- [ ] Confirm process 9989 is stopped
- [ ] Log analysis lab (`grep`, `head`, `tail`)
- [ ] Linux permissions and ownership (`chmod`)
- [ ] Networking and SSH
- [ ] Continued AWS architecture training

Certification target: March 27, 2027. The goal is not simply to pass an exam, but to develop the practical skills required to build, manage and troubleshoot reliable cloud infrastructure.
