# Sysinternals: Practical IR Usage (Windows)

Docs/index: https://learn.microsoft.com/en-us/sysinternals/

## Suggested tools (starter set)
- **Autoruns**: persistence review
- **Process Explorer / Process Monitor**: process inspection and runtime behavior
- **TCPView**: quick network connection review
- **Sigcheck**: signature checks and file metadata
- **PsExec / PsLoggedOn**: admin utilities (use carefully in IR contexts)

## Sigcheck examples
### File signature + VT (Level 2–3)
Sigcheck can validate signing and (optionally) query VirusTotal (org policy dependent).
- Validate what your org allows before using VT submission.

Common usage patterns:
- Check a specific file:
  - `sigcheck.exe -a -h -i C:\Path\to\file.exe`

## Autoruns usage (Level 2)
- Run as admin
- Focus on:
  - Logon
  - Scheduled Tasks
  - Services
  - WMI
  - Drivers

Export findings (if using GUI) and save to your case folder.

## TCPView (Level 1–2)
- Quickly spot unusual remote endpoints
- Correlate PID to process in Process Explorer

## Process Explorer (Level 2)
Check for:
- Unsigned processes in user-writable locations
- Odd parent/child relationships
- Suspicious command lines (if visible)
- DLLs loaded from temp/user paths