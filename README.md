# Linux System Administration, Security and Resource Monitoring

A hands-on Linux administration lab based on a fictional IT services company, **TechNova Systems**. Implemented in Ubuntu on Windows Subsystem for Linux 2 (WSL2), the project covers account lifecycle management, command-specific administrative access, process control, resource analysis and systemd service troubleshooting.

> **Scope:** A local, single-system lab conducted on 2 December 2026. TechNova Systems is a simulated business scenario, not an employer or a live production environment.

## Objectives

- Organize users into departmental groups and manage account lifecycle operations.
- Enforce least privilege through a command-specific sudo policy.
- Inspect Linux processes and practice signals and shell job control.
- Analyze CPU, memory, swap, disk and inode utilization.
- Manage a custom systemd service and diagnose a controlled failure with journald.

## Environment and tools

| Component | Details |
| --- | --- |
| Operating system | Ubuntu (WSL2), x86_64 |
| Shell | Bash |
| Service manager | systemd |
| Access management | useradd, groupadd, usermod, passwd, chage, visudo |
| Process and job tools | ps, pstree, top, pgrep, pidof, kill, jobs, bg, fg, nohup, watch |
| Resource tools | lscpu, nproc, uptime, free, vmstat, df, du, find, lsblk |
| Service and logs | systemctl, journalctl |

## Implementation and results

### 1. User and group administration

Created four department groups and four test users. Assigned primary and supplementary groups, configured passwords, updated account metadata, tested password locking and unlocking, and removed an inactive test account.

| User | Primary group | Supplementary group(s) after updates |
| --- | --- | --- |
| dev1 | tn_developers | tn_operations |
| ops1 | tn_operations | tn_developers |
| sec1 | tn_security | tn_operations |
| support1 | tn_support | None (later removed) |

Representative commands used:

```bash
sudo groupadd tn_developers
sudo useradd -m -s /bin/bash -g tn_developers dev1
sudo usermod -aG tn_operations dev1
id dev1
sudo chage -M 90 dev1
sudo chage -l dev1
sudo usermod -L support1
sudo passwd -S support1
sudo usermod -U support1
sudo userdel -r support1
getent passwd support1
```

**Result:** Department memberships were verified, a 90-day maximum password age was applied to `dev1`, and `support1` was removed from the account database. Password locking disables password authentication; it does not necessarily block every login method.

Evidence: [Account creation](screenshots/01-user-and-group-creation.webp) · [Account lifecycle](screenshots/02-account-lifecycle.webp).

### 2. Least-privilege sudo access

Used `visudo` to define a group-based rule allowing members of `tn_operations` to run one specific command as root:

```sudoers
%tn_operations ALL=(root) /usr/bin/id -u
```

The rule applies to all members of the group, including supplementary members. The lab tested `ops1` before and after adding the rule.

| Test | Observed result |
| --- | --- |
| `sudo id -u` before policy | Denied |
| `sudo -l` after correction | Restricted command listed |
| `sudo id -u` after correction | `0` (root UID) |
| `sudo ls /root` | Denied |

![Verified restricted sudo access](screenshots/05-restricted-sudo-verified.webp)

### 3. Process management and job control

Inspected running processes, PIDs, PPIDs, owners and process trees. Used a disposable `sleep` process to test signals, and practiced suspending, resuming and moving jobs between foreground and background.

```bash
ps aux
ps -ef
pstree -p
pgrep -l sleep
pidof sleep
jobs -l
bg
fg
watch -n 2 uptime
```

**Result:** SIGTERM and SIGHUP successfully stopped sample processes. The standalone SIGKILL attempt encountered a process that had already exited; SIGKILL was successfully demonstrated later through the custom service. Foreground/background job control succeeded. The `nohup` attempt failed because the shell could not write the requested log in the reused home directory; persistence across logout was not verified.

Evidence: [Process listing](screenshots/06-process-list.webp) · [Process tree](screenshots/07-process-tree-and-top.webp) · [Signals](screenshots/08-process-signals.webp) · [Job control](screenshots/09-job-control.webp).

### 4. CPU, memory and storage analysis

```bash
lscpu
nproc
uptime
top
free -h
vmstat 1 5
ps aux --sort=-%cpu | head -6
ps aux --sort=-%mem | head -6
df -h
df -T
df -i
du -sh * | sort -rh
find . -type f -size +15M
lsblk
```

Observed resource snapshot (not a load-test benchmark):

| Metric | Observed value |
| --- | --- |
| Logical CPUs visible to WSL2 | 12 |
| Load average (1, 5, 15 minutes) | 0.07, 0.10, 0.07 |
| Total memory | 3.7 GiB |
| Available memory | 3.2 GiB |
| Used swap | 0 B of 1.0 GiB |
| Linux root filesystem utilization | 1% |
| Linux root filesystem inode utilization | 1% |

Created sample files with `fallocate` and inspected actual sizes. `app.log` ended up at 20 MiB (rather than the planned 10 MiB), `backup.tar` at 20 MiB and `data.txt` at 5 MiB. The file-size search correctly identified both 20 MiB files. The test filenames represent allocated storage, not actual log contents or a valid backup archive.

**Result:** Low resource pressure was observed at the sampled time. The WSL kernel-header device reported 100% utilization but was listed as read-only; it is separate from the Linux root filesystem. No claim is made about system performance under heavy load.

Evidence: [CPU topology](screenshots/10-cpu-information.webp) · [CPU load](screenshots/11-cpu-load.webp) · [Memory](screenshots/12-memory-and-test-files.webp) · [Filesystems](screenshots/13-filesystem-utilization.webp) · [Disk analysis](screenshots/14-inodes-and-large-files.webp).

### 5. Systemd service management

Confirmed systemd as PID 1 and created a dedicated `technova-demo.service` running `/usr/bin/sleep infinity` so that experiments did not require interrupting existing application services.

```bash
sudo systemctl daemon-reload
sudo systemctl start technova-demo
systemctl status technova-demo
sudo systemctl stop technova-demo
sudo systemctl restart technova-demo
sudo systemctl reload technova-demo
sudo systemctl enable technova-demo
systemctl is-enabled technova-demo
sudo systemctl disable technova-demo
systemctl is-enabled technova-demo
```

**Result:** The service was started, stopped, restarted and its startup state changed from enabled to disabled. The reload operation used a demonstration hook; it did not reload a real application configuration.

Evidence: [Service inventory](screenshots/15-systemd-services.webp) · [Unit files](screenshots/16-unit-files.webp) · [Service lifecycle](screenshots/17-service-lifecycle.webp).

### 6. Service incident simulation and recovery

Simulated a controlled service failure, inspected the exit reason through systemd and journal logs, then restarted the service and verified recovery.

```mermaid
flowchart LR
    A[Active demo service] --> B[Send SIGKILL]
    B --> C[Failed state]
    C --> D[Inspect journal logs]
    D --> E[Restart service]
    E --> F[Verify active state]
```

```bash
sudo systemctl kill -s SIGKILL technova-demo
systemctl status technova-demo
sudo journalctl -u technova-demo
sudo journalctl -n 10
sudo journalctl -p err
sudo journalctl -xe
sudo journalctl -b
sudo journalctl --since '1 hour ago'
sudo journalctl -u technova-demo --since today
sudo systemctl restart technova-demo
systemctl is-active technova-demo
systemctl status technova-demo
```

**Result:** Systemd reported `failed (Result: signal)` and `code=killed, signal=KILL`. After restart, the service returned to `active (running)` with a new main PID (2682 before failure; 3075 after recovery).

![Simulated service failure](screenshots/18-service-failure.webp)

![Successful service recovery](screenshots/22-service-recovery.webp)

Additional evidence: [Detailed diagnostics](screenshots/19-journal-diagnostics.webp) · [Boot logs](screenshots/20-boot-logs.webp) · [Recent logs](screenshots/21-recent-journal-logs.webp).

## Troubleshooting and lessons learned

| Issue | Observation and outcome |
| --- | --- |
| Incorrect sudo command | Initially used `/usr/bin/id-u`; corrected to `/usr/bin/id -u` and verified allowed/denied access. |
| Reused home directories | Existing ownership caused permission warnings; ownership repair was not performed during the lab. |
| Password confirmation mismatch | Retried `passwd ops1` successfully. |
| Standalone SIGKILL | The process had already exited. A later systemd SIGKILL test succeeded. |
| nohup redirection | Log creation failed due to home directory permissions. Persistent execution remains a follow-up test. |
| Cleanup warnings | Some home directories were not automatically removed because their ownership did not match the recreated accounts. Missing mail spool warnings also appeared. |

## Cleanup and governance

Cleanup was completed by the project author after the lab. No final cleanup screenshots were captured; the final system state is therefore not independently evidenced here. The planned cleanup included removing the custom service, sudo rule, test accounts, groups and temporary files, and stopping test processes.

The [Linux Administration Governance Plan](Governance-Plan.md) describes proposed operational controls for a real organization. These policies are recommendations, not claims of production implementation.

## Repository contents

```text
linux-system-administration/
├── README.md
├── Governance-Plan.md
├── configurations/
│   ├── technova.sudoers
│   └── technova-demo.service
└── screenshots/
    ├── README.md
    └── 22 annotated-by-index terminal screenshots (.webp)
```

The configuration files are reconstructed examples based on the lab instructions and observed behavior, not exported copies from the host. The screenshots are original terminal captures with the Windows taskbar cropped out; [the screenshot index](screenshots/README.md) identifies every capture. No password hashes or plaintext passwords are intentionally included.

## Skills demonstrated

Linux administration · User and group management · Least privilege · Bash job control · Process inspection and signals · CPU, RAM and disk monitoring · systemd · journald · Incident diagnosis and recovery · Operational documentation
