# Evidence Handling (Practical)

## Principles
- **Don’t destroy evidence**: avoid uninstalling tools, “cleaners”, random reboots.
- **Minimize changes**: every action changes the system state.
- **Document everything**: commands, times, outputs, who did what.
- **Chain of custody**: if this might become a legal matter, track possession and transfers.

## Quick do / don’t
### Do
- Capture system time + timezone.
- Save command outputs to files in a case folder.
- Hash collected files when practical (esp. archives, exported logs).
- Keep originals read-only where possible (external media, secure share).

### Don’t
- Run “killall suspicious” without capturing process details first.
- Delete files “to be safe”.
- Reboot unless necessary (and document why).

## Case folder suggestion
- `C:\IR\CASE-YYYYMMDD-<ticket>\`
  - `notes\`
  - `live-response\`
  - `evtx\`
  - `parsed\`
  - `chainsaw\`
  - `hashes\`