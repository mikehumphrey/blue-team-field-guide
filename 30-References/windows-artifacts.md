# Windows Artifacts (Starter Reference)

This is a starter list of common artifacts useful for triage and investigations.

## Event logs (EVTX)
- Security: auth, process creation (if enabled), policy changes
- System: services, driver loads, crashes
- Application: app-specific issues
- PowerShell Operational: script execution context (if enabled)
- Sysmon: rich telemetry (if deployed)

## Registry hives
- SYSTEM / SOFTWARE / SAM / SECURITY (machine)
- NTUSER.DAT (per-user)
- Amcache hive: `C:\Windows\AppCompat\Programs\Amcache.hve`

## File system artifacts
- Prefetch: `C:\Windows\Prefetch\` (if enabled)
- LNK files, Jump Lists (user activity)
- Scheduled tasks definitions
- Services binaries and config