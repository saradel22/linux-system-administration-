# Screenshot evidence index

22 terminal captures from the local TechNova lab, in chronological order. The Windows taskbar was cropped; terminal content was retained. Some captures show unsuccessful attempts, deliberately retained to document troubleshooting. Review the visible hostname and system details before public sharing.

| Capture | Evidence |
| --- | --- |
| [01-user-and-group-creation ](01-user-and-group-creation.webp) | Department groups, account creation, passwords and memberships. |
| [02-account-lifecycle ](02-account-lifecycle.webp) | Account metadata, password aging, lock/unlock and account removal. |
| [03-sudo-before-policy ](03-sudo-before-policy.webp) | Baseline sudo denial and initial policy configuration. |
| [04-sudo-policy-troubleshooting ](04-sudo-policy-troubleshooting.webp) | Initial policy listed an incorrect command path (missing space before the argument). |
| [05-restricted-sudo-verified ](05-restricted-sudo-verified.webp) | Corrected policy: UID 0 returned for the allowed command; root directory listing denied. |
| [06-process-list ](06-process-list.webp) | Process list and owners using ps. |
| [07-process-tree-and-top ](07-process-tree-and-top.webp) | Parent/child process hierarchy and live monitoring. |
| [08-process-signals ](08-process-signals.webp) | SIGTERM and SIGHUP succeeded; standalone SIGKILL attempt found no running target. |
| [09-job-control ](09-job-control.webp) | Suspend, resume, foreground and watch commands; nohup attempt failed on output redirection. |
| [10-cpu-information ](10-cpu-information.webp) | CPU architecture and logical processor information. |
| [11-cpu-load ](11-cpu-load.webp) | Available CPU count, load averages and live utilization. |
| [12-memory-and-test-files ](12-memory-and-test-files.webp) | CPU/memory process ranking, free, vmstat and test-file creation. |
| [13-filesystem-utilization ](13-filesystem-utilization.webp) | File sizes, disk capacity and filesystem types. |
| [14-inodes-and-large-files ](14-inodes-and-large-files.webp) | Inode usage, directory sizes, sorted files and large-file search. |
| [15-systemd-services ](15-systemd-services.webp) | systemd as PID 1 and loaded services. |
| [16-unit-files ](16-unit-files.webp) | Installed unit files and startup states. |
| [17-service-lifecycle ](17-service-lifecycle.webp) | Demo service start, stop, restart, reload hook, enable and disable. |
| [18-service-failure ](18-service-failure.webp) | Controlled SIGKILL, failed service status and journal evidence. |
| [19-journal-diagnostics ](19-journal-diagnostics.webp) | Detailed journal explanation of signal termination and failed state. |
| [20-boot-logs ](20-boot-logs.webp) | Current boot journal. |
| [21-recent-journal-logs ](21-recent-journal-logs.webp) | Time-filtered journal entries. |
| [22-service-recovery ](22-service-recovery.webp) | Service-specific logs and verified active state after restart. |
