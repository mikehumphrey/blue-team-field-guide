# Eric Zimmerman Tools: Triage & Parsing (Windows)

Primary index/docs: https://ericzimmerman.github.io/#!index.md

Goal: convert raw artifacts (EVTX, registry hives, Amcache, etc.) into **queryable CSV/JSON** and timelines.

## Common workflow (recommended)
1. **Collect** artifacts into a case folder
2. **Parse** artifacts to CSV (or JSON)
3. **Review** with timeline + focused searches
4. **Hunt** EVTX with Chainsaw/Sigma where useful

## EVTX parsing: EvtxECmd (Level 1–2)
Parse a directory of event logs to CSV:
```powershell
EvtxECmd.exe -d "C:\Windows\System32\winevt\Logs" --csv "C:\IR\CASE-YYYYMMDD-001\parsed\evtx"
```

Tips:
- Start with Security, System, PowerShell logs, and Sysmon (if present)
- Keep outputs separated by host/case

## Registry parsing: RECmd (Level 2)
Parse a hive with a batch of known keys (using RECmd batch files):
```powershell
RECmd.exe -f "C:\IR\CASE-YYYYMMDD-001\hives\SYSTEM" --csv "C:\IR\CASE-YYYYMMDD-001\parsed\registry"
```

## Amcache parsing (Level 2)
```powershell
AmcacheParser.exe -f "C:\Windows\AppCompat\Programs\Amcache.hve" --csv "C:\IR\CASE-YYYYMMDD-001\parsed\amcache"
```

## $MFT parsing: MFTECmd (Level 2–3)
```powershell
MFTECmd.exe -f "C:\$MFT" --csv "C:\IR\CASE-YYYYMMDD-001\parsed\mft"
```

## Prefetch parsing (Level 2)
```powershell
PECmd.exe -d "C:\Windows\Prefetch" --csv "C:\IR\CASE-YYYYMMDD-001\parsed\prefetch"
```

## Notes / cautions
- Some artifacts may not exist depending on OS version, policy, or hardening.
- Ensure you have appropriate permissions and that collection aligns with policy.