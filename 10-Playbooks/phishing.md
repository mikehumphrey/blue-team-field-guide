# Playbook: Phishing (Windows / M365-heavy environments)

## Triage
- Identify impacted user(s)
- Determine: credential phishing vs malware attachment vs OAuth consent
- Collect:
  - Email headers / message ID
  - Attachment hashes (if any)
  - URLs/domains
  - User sign-in logs (if available)

## Containment
- Reset passwords / revoke sessions (as appropriate)
- Disable inbox rules created by attacker
- Block sender domain / URL if high confidence
- Remove malicious emails from mailboxes (if tooling supports it)

## Follow-up
- Check for:
  - New MFA methods registered
  - New OAuth apps granted consent
  - Unusual mailbox forwarding rules
  - Lateral movement from the user’s workstation