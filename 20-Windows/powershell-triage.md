# PowerShell Triage Commands (Windows)

Use a case folder and save outputs:
- Example: `C:\IR\CASE-YYYYMMDD-001\live-response\`

> Note: some commands require admin.

## Setup: case folder (Level 1)
```powershell
$CaseRoot = "C:\IR\CASE-YYYYMMDD-001"
New-Item -ItemType Directory -Force -Path "$CaseRoot\live-response","$CaseRoot\notes","$CaseRoot\hashes" | Out-Null
```

## System context (Level 1)
```powershell
hostname
whoami
Get-Date
Get-TimeZone
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, LastBootUpTime
```

## Users / logons (Level 1–2)
```powershell
query user
Get-LocalGroupMember -Group "Administrators"
```

## Processes (Level 1–2)
```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 30 Name,Id,CPU,Path
```

## Services (Level 1–2)
```powershell
Get-Service | Where-Object {$_.Status -eq "Running"} | Sort-Object Name
```

## Scheduled tasks (Level 2)
```powershell
Get-ScheduledTask | Select-Object TaskName,TaskPath,State
```

## Network (Level 1–2)
```powershell
ipconfig /all
route print
arp -a
Get-NetTCPConnection | Sort-Object State,LocalPort | Select-Object -First 200
Get-NetUDPEndpoint | Select-Object -First 200
```

## Save to files (Level 1)
```powershell
Get-Process | Select-Object Name,Id,Path | Out-File "$CaseRoot\live-response\processes.txt"
Get-NetTCPConnection | Out-File "$CaseRoot\live-response\net_tcp.txt"
ipconfig /all | Out-File "$CaseRoot\live-response\ipconfig_all.txt"
```

## PowerShell logging (Level 2)
Check whether you have:
- Script Block Logging
- Module Logging
- Transcription

You can inspect common policy locations:
```powershell
reg query "HKLM\Software\Policies\Microsoft\Windows\PowerShell" /s
```