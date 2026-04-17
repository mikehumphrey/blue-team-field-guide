# Blue Team Field Guide (Windows-first)

A practical field guide for **Blue Team** work during and after security events, geared primarily toward **Windows environments**. Content ranges from beginner to advanced, with an emphasis on **repeatable triage**, **forensic artifact collection**, and **event log hunting**.

This repo intentionally leans on widely used tooling:
- **Sysinternals Suite** (Microsoft): https://learn.microsoft.com/en-us/sysinternals/
- **Eric Zimmerman Tools**: https://ericzimmerman.github.io/#!index.md
- **Chainsaw (WithSecureLabs)**: https://github.com/WithSecureLabs/chainsaw
- **Sigma rules**: https://github.com/SigmaHQ/sigma

## How to use this repo during an incident
1. Start with: `00-Quick-Start/triage-checklist.md`
2. Pick the relevant playbook: `10-Playbooks/`
3. Use the command/tool pages in: `20-Windows/`
4. Document as you go using templates in: `40-Templates/`

## Repository layout
- `00-Quick-Start/` — checklists, evidence handling, comms templates
- `10-Playbooks/` — incident response playbooks by scenario
- `20-Windows/` — PowerShell, Sysinternals, Zimmerman tools, Chainsaw workflows
- `30-Reference/` — Windows artifacts/log sources reference
- `40-Templates/` — report templates, timeline templates, decision logs

## Levels
Each page uses these tags:
- **Level 1 (Beginner)**: safe/standard, low risk, minimal interpretation required
- **Level 2 (Intermediate)**: requires some context; may be noisy
- **Level 3 (Advanced)**: higher impact/noise; often requires admin; use with care

## Safety / authorization
This guide is for **authorized defensive use**. Ensure you have permission to collect and analyze data. Follow your org’s policies for privacy, legal, and evidence handling.

## Contributing
PRs welcome. Keep additions:
- Copy/paste friendly
- Explicit about prerequisites (admin rights, logging requirements, etc.)
- Clear about expected output and interpretation