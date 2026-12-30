# Task Scheduler Reboot Loop — Root Cause Analysis & Remediation

**Environment:** Windows Server 2025 (Build 26100), VMware Workstation
**Domain:** CYBER07, Domain Controller DC-01

## Summary

A scheduled task was configured to trigger on Event ID 4624 (successful
logon) and execute `shutdown /r /f /t 0`, intended to restart the server on
every successful login. Instead of triggering on interactive user logons
only, the task fired on *every* 4624 event — including service and system
account logons that occur during boot — causing the server to enter an
infinite reboot loop before ever reaching the login screen.

This report documents the configuration, root cause investigation, and four
independent remediation methods tested.

## Root Cause

The trigger was configured via Task Scheduler's **Basic** event mode, which
auto-populated the provider name as `Microsoft Windows security auditing.`
— a cosmetic label from the UI's dropdown, not the actual Windows event
provider name (`Microsoft-Windows-Security-Auditing`). This mismatch meant
the trigger's underlying XML query never matched real events, so the task
silently failed to fire under normal testing.

Once the trigger was corrected to use the proper provider name, it started
firing correctly — but too broadly, since Event ID 4624 fires for any
successful logon (including system/service accounts at boot), not just
interactive user sessions. This triggered the reboot loop.

```xml
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">*[System[Provider[@Name='Microsoft-Windows-Security-Auditing']
    and EventID=4624]]</Select>
  </Query>
</QueryList>
```

## Investigation Process

1. Verified Event ID 4624 events were genuinely being generated
   (`Get-WinEvent`) — confirmed events existed every few seconds.
2. Inspected the task's trigger subscription XML — found the provider name
   mismatch.
3. Corrected the trigger and observed the resulting reboot loop.
4. Correlated System log Event ID 1074 (restart events) to confirm the task
   was the cause, firing roughly once per minute, matching the pattern of
   boot-time service logons.

## Remediation — 4 Methods Tested

| Method | Approach | When Usable |
|---|---|---|
| 1 | `Disable-ScheduledTask` via PowerShell | Only if the system is reachable before reboot completes |
| 2 | Delete task file via Windows Recovery Environment (`C:\Windows\System32\Tasks\`) | When system can't reach desktop |
| 3 | Rename the executed script (`test.bat` → `test.bak`) from Recovery | Prevents the restart command from being found |
| 4 | `Stop-ScheduledTask` + `Unregister-ScheduledTask` | Required even after method 2, since deleting the task *file* doesn't remove its *registration* |

Verified fix: server uptime confirmed 0 days 23 hours with no further
restarts after full task removal.

## Lessons for SOC Work

- Event ID 4698 (new scheduled task created) and repeated 1074 events
  (system restart) are recommended monitoring points — a scheduled task
  that triggers on a common security event and performs a destructive
  action is a legitimate persistence/sabotage pattern worth detecting.
- UI-friendly labels (like Task Scheduler's "Basic" trigger dropdown) can
  silently diverge from the actual underlying event provider name —
  always verify trigger XML when a task doesn't behave as expected.

## Full Report

[Download the original PDF](./Task_Scheduler_Event_Viewer_Report.pdf)
