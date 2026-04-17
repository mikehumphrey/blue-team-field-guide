# Chainsaw: Sigma Hunting for Windows Event Logs

Repo: https://github.com/WithSecureLabs/chainsaw  
Purpose: run Sigma-like detections and searches directly against Windows EVTX.

## Quick start approach
1. Collect EVTX files (or export via EvtxECmd)
2. Get a Sigma ruleset (start with SigmaHQ, then customize)
3. Run Chainsaw hunts and triage results

## Example: hunt a folder of EVTX (Level 2)
```powershell
# Example layout:
#   C:\IR\CASE-YYYYMMDD-001\evtx\  (raw logs)
#   C:\IR\CASE-YYYYMMDD-001\chainsaw\ (outputs)

chainsaw.exe hunt "C:\IR\CASE-YYYYMMDD-001\evtx" ^
  --rules "C:\Tools\sigma" ^
  --output "C:\IR\CASE-YYYYMMDD-001\chainsaw"
```

## Example: focused search (concept)
Use search when you have a known indicator (e.g., command line fragment, domain, user).
- Keep searches narrow to reduce noise.
- Save commands used + results.

## Operational notes
- Hunting value is much higher when you have:
  - Process creation logs (Security 4688 and/or Sysmon Event ID 1)
  - PowerShell logs (Operational)
  - Adequate audit policy coverage
- Expect false positives until you tune rules for your environment.