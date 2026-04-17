# Triage Checklist (Windows-first)

Goal: produce a **clear situation report** (what happened, scope, impact, current risk) while preserving evidence and enabling containment.

## 0) Before touching the endpoint (2 minutes)
- Confirm **who reported** the issue and **when** (capture exact timestamps).
- Identify the asset: hostname, IP, user, physical location, owner/team.
- Decide: **remote triage** vs **hands-on** vs **isolate immediately**.

**If ransomware is suspected (active encryption):**
- Consider immediate containment: isolate host from network (see “Containment decision” section).
- Avoid actions that destroy evidence, but prioritize stopping spread.

## 1) Start a case log (Level 1)
Create a simple timeline doc immediately.
- Use: `40-Templates/incident-notes.md`

Record:
- Your name, date/time (with timezone)
- Who requested action
- Actions taken (with times)
- Commands run and outputs saved

## 2) Containment decision (Level 2)
Choose one:
- **Monitor** (no isolation): only if low confidence / low impact and you need intel.
- **Isolate host**: most common for confirmed compromise.
- **Disable accounts**: for confirmed credential compromise.
- **Block IOCs**: if you have high-confidence IOCs and low false-positive risk.

Document the decision and rationale.

## 3) Minimal host triage (first 10–20 minutes)
### Identity / time context (Level 1)
- Hostname, OS version, uptime
- Current user(s), logged-on sessions
- Current time and timezone
- Network configuration (IP/DNS/GW)

### Running state (Level 1–2)
- Running processes (look for odd paths, LOLBins, user-writable execution)
- Services (new/unknown, recently created)
- Scheduled tasks
- Startup persistence

### Network state (Level 1–2)
- Listening ports
- Established connections
- DNS cache (if useful)
- Proxy config / WinHTTP proxy

### Evidence-friendly collection (Level 2)
Prefer “collect outputs to a folder” over ad-hoc screenshots.

Suggested working directory (example):
- `C:\IR\CASE-<ticket-or-date>\`

## 4) Event log + artifact collection (Level 2)
If you can, collect:
- Windows Event Logs (`C:\Windows\System32\winevt\Logs\*.evtx`)
- Prefetch (if enabled): `C:\Windows\Prefetch\`
- Registry hives (SYSTEM, SOFTWARE, SAM, SECURITY; NTUSER.DAT)
- Amcache: `C:\Windows\AppCompat\Programs\Amcache.hve`
- Jump Lists, LNK files (user profile artifacts)

Then parse with Eric Zimmerman tools and/or hunt with Chainsaw.

## 5) Triage outputs: what “good” looks like
At the end of triage you should have:
- A short narrative: “Observed X, likely Y, impact Z”
- A timeline with key events and timestamps
- List of affected hosts/users
- High-confidence IOCs (hashes, domains, IPs, command lines)
- Recommended containment/eradication steps

## 6) Escalation triggers (Level 1)
Escalate immediately if you see:
- Evidence of lateral movement (remote services, WMI, PsExec-like patterns)
- Credential dumping indicators (LSASS access, suspicious drivers)
- Domain controller involvement
- Data exfiltration indicators (large outbound transfers, unusual cloud uploads)
- Signs of ransomware staging / encryption activity