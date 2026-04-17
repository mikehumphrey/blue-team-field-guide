# Playbook: Ransomware (Windows)

## Immediate priorities
- Stop spread
- Preserve evidence
- Identify encryption scope and initial access

## Triage
- Confirm active encryption vs post-encryption
- Identify affected shares, servers, endpoints
- Capture:
  - Ransom note files (hash + copy)
  - Suspicious executables/scripts (hash + copy)
  - Event logs and artifact triage

## Containment
- Isolate impacted hosts
- Disable compromised accounts
- Consider disabling SMB where appropriate (environment-specific)
- Block known C2/IOCs

## Eradication / Recovery
- Determine entry vector (RDP, VPN, email, exploit)
- Restore from known-good backups
- Validate backups are not compromised
- Rotate credentials broadly if needed

## Post-incident
- Improve logging: Sysmon, PowerShell logging, process creation, command line auditing
- Add detections (Sigma/Chainsaw/EDR)
- Harden remote access and admin practices