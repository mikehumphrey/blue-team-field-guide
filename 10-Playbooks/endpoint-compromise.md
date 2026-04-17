# Playbook: Suspected Endpoint Compromise (Windows)

## Indicators
- Suspicious process execution, LOLBins, odd parent/child chains
- Unusual persistence (Run keys, scheduled tasks, services)
- Unexpected outbound connections / beaconing
- AV/EDR alerts

## Triage
- Run quick triage checklist: `00-Quick-Start/triage-checklist.md`
- Capture process list + network connections
- Collect relevant event logs (Security, System, PowerShell, Sysmon if present)

## Containment
- Isolate host (EDR isolation or network quarantine)
- Disable or reset compromised accounts (coordinate with IAM)
- Block known-bad IOCs (only high confidence)

## Eradication
- Remove persistence mechanisms
- Remove malicious binaries / scripts
- Patch exploited vulnerabilities
- Rotate credentials if credential access is suspected

## Recovery
- Reconnect host only after validation
- Validate with re-hunting (Chainsaw/Sigma, EDR queries)
- Monitor for recurrence

## Lessons learned
- Identify initial access vector
- Identify detection gaps (logging, Sysmon coverage, audit policy)
- Improve hardening and alerting