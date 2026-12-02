# Linux Administration Governance Plan

**Scenario:** TechNova Systems (fictional organization)  
**Status:** Proposed operational policy, informed by the local Linux administration lab.

## 1. Account lifecycle and group access

- Require an approved request, named owner and department before creating accounts. Use individual accounts rather than shared administrator identities.
- Assign only required primary and supplementary groups; review memberships monthly and whenever employees change roles.
- Disable departing or inactive accounts promptly following approval. Revoke keys, tokens and active sessions where appropriate, and preserve required business data before deleting an account or home directory.
- Verify home directory ownership and permissions at creation and after account migration; never recursively change ownership or delete an existing directory without checking its contents and owner.

## 2. Authentication and sudo

- Use strong unique passwords, secure SSH authentication and MFA where supported. Do not publish password hashes or secrets.
- The lab tested a 90-day maximum password age; actual expiry policies should follow organizational requirements and risk, with password changes required upon suspected compromise rather than arbitrary rotation by default.
- Approve administrative access through a documented request. Use command-specific sudo rules and group membership instead of granting unrestricted root access.
- Validate changes with `visudo -c`, test both permitted and denied commands, and review privileged access monthly.

## 3. Process and job control

- Identify process owner, PID, parent PID and resource usage before intervening. Prefer a graceful stop or service-manager operation before SIGKILL.
- Verify termination and record any disruptive action. Never target broad system or root-owned process sets without a reviewed incident procedure.
- For long-running work, use an appropriate service, job scheduler or persistent execution method with approved writable log paths; verify completion and clean up temporary processes.

## 4. Resource monitoring

| Frequency | Review | Suggested response |
| --- | --- | --- |
| Continuous where tooling is available | CPU/load, available RAM, swap activity and filesystem capacity | Alert on sustained unusual conditions rather than isolated samples |
| Daily | Disk and inode utilization, failed units and abnormal processes | Investigate growing directories, errors and resource-heavy tasks |
| Weekly | Resource trends and log retention | Review capacity, rotation and recurring incidents |
| Monthly | Access inventory, service inventory and monitoring thresholds | Review permissions and tune alerts |

Illustrative starting alert thresholds: sustained CPU above 80%, low available memory below 10%, or writable application filesystem/inode utilization above 80%. Tune these to the workload and distinguish read-only system mounts from writable storage.

## 5. Service management

- Maintain a service inventory with owner, purpose, startup requirement and recovery procedure. Enable only approved services at boot.
- Validate configuration changes and plan maintenance windows, backups and rollback procedures. Use dedicated test services for failure exercises.
- Verify service health after changes using service status, logs and, for real applications, functional checks.

## 6. Log review and incident response

- Review service errors and authentication activity regularly. Protect journal access, configure suitable retention and avoid unnecessary personal data in logs.
- During an incident: identify the affected service, inspect status and relevant journal entries, determine the failure reason, perform approved recovery, and verify results. Escalate repeated failures.
- Record the issue, timestamps, observed errors, commands, impact, resolution and preventive measures in an incident record.

## 7. Documentation and audit

- Record every administrative change with the request, approver, operator, reason, verification evidence and rollback plan.
- Review group membership and sudo permissions monthly; audit inactive accounts, service inventory and documentation quarterly.
- Retain only necessary sanitized evidence and verify test-resource cleanup at the end of exercises.

These procedures support secure access, controlled administration, resource visibility and repeatable service recovery. They are proposed policies; continuous monitoring, scheduled reviews and organization-wide enforcement were not implemented in the local lab.
