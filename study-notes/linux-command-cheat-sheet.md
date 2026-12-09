# Linux & Cloud Engineering — Command Cheat Sheet
Days 1–2 | AWS SAA-C03 learning journal

Run commands individually unless connected by a shell operator. Examples use the Kali lab environment; replace sample PIDs and filenames with actual values. Some commands have only been introduced, not yet practiced.

## File management
| Command | Use case |
|---|---|
| `pwd` | Show working directory |
| `ls`, `ls -a`, `ls -l`, `ls -la`, `ls -lh` | List files; include hidden files; show details; combine both; show readable sizes |
| `cd aws-linux-labs`, `cd ~/aws-linux-labs` | Navigate relative to current directory or home |
| `cd ~`, `cd ..`, `cd /` | Home, parent, root directory |
| `mkdir labs`, `mkdir -p labs` | Create directory; create missing parents and tolerate existing directory |
| `touch report.txt` | Create empty file or update timestamps |
| `cat report.txt` | Read file |
| `cat > report.txt` | Write input to file (Ctrl+D to finish); overwrites existing contents |
| `cp report.txt backup.txt` | Copy file |
| `mv report.txt backup.txt` | Rename or move file |
| `rm report.txt`, `rmdir labs` | Delete file; delete empty directory |
| `echo "Hello"`, `printf 'Hello\n'` | Print text; formatted text with newline |

## System identification
| Command | Use case |
|---|---|
| `whoami`, `hostname` | Effective username; machine name |
| `uname -a`, `cat /etc/os-release` | Kernel/architecture; distribution/version |
| `lscpu` | CPU count and architecture |
| `uptime` | Uptime and 1-, 5-, 15-minute load averages |
| `id`, `groups`, `id developer1` | User/group IDs; current groups; another user's groups |

## Resource and process management
| Command | Use case |
|---|---|
| `free -h` | RAM and swap; focus on available memory |
| `top` | Live CPU, memory and process statistics |
| `ps aux` | Process snapshot |
| `ps -p 9989` | Inspect specific PID |
| `ps -p 9989 -o pid,user,pcpu,pmem,args` | PID, owner, resource usage and command |
| `kill PID`, `kill -15 PID`, `kill -SIGTERM PID` | Request termination; replace PID with actual number |
| `kill -9 PID` | Forced termination; last resort |
| `yes > /dev/null &` | Local CPU test; stop promptly after observation |
| `sleep 600 &` | Temporary background test process |
| `pid=$!`, `echo $pid`, `echo $!` | Save/display latest background PID |
| `kill "$pid"` | Terminate saved test PID after confirming identity |

Top keys: `P` CPU sort; `M` memory sort; `1` individual CPUs; `k` signal process; `c` command line; `T` accumulated CPU time; `h` help; `q` quit.

CPU metrics: `us` user, `sy` kernel, `id` idle, `wa` I/O wait, `ni` niced user tasks, `st` hypervisor steal. Load average is not CPU percentage. A single fully busy CPU on a four-vCPU machine accounts for about 25% overall capacity.

## Disk management
| Command | Use case |
|---|---|
| `df -h`, `df -h /` | All mounted filesystem capacities; root filesystem capacity |
| `du -sh ~`, `du -sh /var/log` | Home or log directory size |
| `du -h --max-depth=1` | Immediate subdirectory sizes |
| `du -h --max-depth=1 ~ \| sort -hr` | Largest home directories first |
| `sudo du -xh --max-depth=1 / \| sort -hr` | Largest top-level directories on root filesystem |
| `sort -hr` | Descending human-readable size sort |

## Permissions and ownership
| Command | Use case |
|---|---|
| `ls -l deploy.sh`, `stat deploy.sh` | Permissions/ownership; detailed metadata and timestamps |
| `stat -c '%a %A %n' deploy.sh` | Numeric and symbolic permissions side by side |
| `chmod u+x deploy.sh`, `chmod u-x deploy.sh` | Add/remove owner execute |
| `chmod g+rw deploy.sh`, `chmod g+w deploy.sh`, `chmod g-w deploy.sh` | Add group read/write; add/remove group write |
| `chmod o+x deploy.sh`, `chmod o-rwx deploy.sh`, `chmod o= deploy.sh` | Add others execute; remove all others permissions |
| `chmod u=rw,g=r,o= config.txt` | Set exact permissions to 640 |
| `chmod 755 deploy.sh` | Set owner rwx, group/others r-x |
| `chmod 400 cloud-server.pem` | Owner read only; restrict private key |
| `chmod 600 cloud-server.pem` | Owner read/write only |
| `sudo groupadd cloudteam` | Create group |
| `getent group cloudteam` | Look up group record |
| `sudo usermod -aG cloudteam kali` | Append supplementary group membership; do not omit -a |
| `sudo useradd -m -s /bin/bash developer1` | Create user with home and Bash shell |
| `sudo usermod -aG cloudteam developer1` | Add developer to group |
| `sudo chgrp cloudteam deploy.sh` | Change file's assigned group |
| `sudo chown developer1 deploy.sh` | Change owner |
| `./deploy.sh` | Execute a script in current directory |

Permissions: r=4, w=2, x=1, -=0. Ignore the first file-type character, then split into owner, group, others. Example: `- | rwx | r-x | r--` = 754. Values: 0=---, 1=--x, 2=-w-, 3=-wx, 4=r--, 5=r-x, 6=rw-, 7=rwx. Owner/group/others permissions are selected, not added together. Group changes may require a fresh login. Avoid chmod 777 as a routine fix.

## Log analysis
| Command | Use case |
|---|---|
| `cat application.log` | Read small log file |
| `grep "ERROR" application.log` | Filter error lines |
| `grep -c "ERROR" application.log` | Count matching lines (not occurrences) |
| `grep -n "ERROR" application.log` | Show line numbers |
| `grep -i "database" application.log` | Case-insensitive search |
| `grep -ic "database" application.log` | Count database-related lines, ignoring case |
| `grep -E "ERROR\|WARNING" application.log` | Match either pattern |
| `grep -C 1 "ERROR" application.log` | Include one surrounding line on each side |
| `head -n 3 application.log`, `tail -n 3 application.log` | First/last three lines |
| `tail -n 5 application.log` | Last five lines |
| `tail -f application.log` | Follow new log entries; Ctrl+C to exit |
| `grep "ERROR" application.log \| tail -n 2` | Last two matching error lines |

## Networking
| Command | Use case |
|---|---|
| `ip addr` | Inspect network interfaces and addresses |
| `ip route` | Inspect routing table and default gateway |
| `ping -c 4 8.8.8.8` | Test external IP reachability with four ICMP requests |
| `ping -c 4 google.com` | Test name resolution and ICMP reachability |
| `dig google.com`, `dig +short google.com` | DNS lookup; concise results |
| `cat /etc/resolv.conf` | Inspect resolver configuration |
| `curl -I https://example.com` | Request HTTPS response headers |
| `ss -tuln` | Inspect listening TCP/UDP sockets numerically |
| `curl -I http://localhost` | Test local HTTP service |

Ports: SSH 22, DNS 53 (TCP/UDP), HTTP 80, HTTPS 443, MySQL 3306, PostgreSQL 5432, RDP 3389. HTTP: 200 success, 301 redirect, 403 forbidden, 404 not found, 500 server error, 502 bad gateway, 503 unavailable, 504 gateway timeout.

## Package and service management
| Command | Use case |
|---|---|
| `sudo apt update` | Refresh package index |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install nginx -y` | Install Nginx and auto-confirm prompts |
| `sudo systemctl start nginx` | Start Nginx |
| `systemctl status nginx` | Inspect service status |
| `systemctl is-active nginx` | Check current running state |
| `systemctl is-enabled nginx` | Check boot configuration |
| `sudo systemctl enable nginx` | Configure startup at boot |
| `sudo systemctl disable nginx` | Remove boot enablement |
| `sudo systemctl stop nginx` | Stop service |
| `sudo systemctl restart nginx` | Restart service |
| `sudo systemctl reload nginx` | Reload service configuration |
| `sudo journalctl -u nginx -n 15 --no-pager` | Inspect recent service logs |
| `sudo ss -tulnp` | Inspect sockets and associated processes |
| `sudo nano /var/www/html/cloud.html` | Edit webpage |
| `ls -ld /var/www/html` | Inspect directory itself |
| `curl -I http://localhost/cloud.html` | Verify custom page HTTP headers |
| `sudo apt install spice-vdagent -y` | Install SPICE guest agent for compatible UTM clipboard sharing |
| `sudo poweroff` | Shut down VM |

## Shell operators
| Operator | Use case |
|---|---|
| `~`, `.`, `..`, `/` | Home, current directory, parent, root |
| `*` | Filename wildcard |
| `>` / `>>` | Overwrite / append standard output |
| `\|` | Pipe standard output into another command |
| `&` | Run in background |
| `;` | Run commands sequentially regardless of success |
| `&&` | Run next command only on success |
| `\|\|` | Run next command only on failure |
| `<<'EOF'` | Quoted here-document: multiline literal input ending at EOF on its own line |
| `/dev/null` | Discard output |

## Git — introduced, not yet practiced in terminal
| Command | Use case |
|---|---|
| `git clone URL` | Copy remote repository locally |
| `git status` | Inspect staged and unstaged changes |
| `git add FILE` | Stage selected file |
| `git commit -m "Message"` | Record staged changes |
| `git push` | Send commits to remote |

## Troubleshooting quick reference
| Problem | First checks |
|---|---|
| Slow server | `top`, `free -h`, `df -h` |
| High CPU | `top`, `ps -p PID` |
| Memory pressure | `free -h`, `top` (M) |
| Full filesystem | `df -h /`, `du`, `sort -hr` |
| Permission denied | `whoami`, `id`, `ls -l`, `stat` |
| Application error | `grep`, `tail` |
| Cannot reach external IP | `ip addr`, `ip route`, `ping` |
| IP reachable but name fails | `dig`, `cat /etc/resolv.conf` |
| Website unavailable | `curl -I`, `ss -tuln`, `systemctl status nginx` |

Identify → Investigate → Resolve → Verify. Never publish credentials, private keys, or sensitive configuration to GitHub.
