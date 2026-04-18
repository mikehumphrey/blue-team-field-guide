# Chainsaw: Sigma Hunting for Windows Event Logs

Repo: https://github.com/WithSecureLabs/chainsaw  
Purpose: Run Sigma-like detections and searches directly against Windows EVTX.

## Quick start approach
1. Collect EVTX files (or export via EvtxECmd)
2. Get a Sigma ruleset (start with SigmaHQ, then customize)
3. Run Chainsaw hunts and triage results

---

## Setup scripts

These scripts pull the latest Chainsaw release and SigmaHQ core ruleset
into a common tools directory. Run once per workstation or IR jump box.

> **Prerequisite:** Internet access to github.com. Run from an elevated
> prompt (admin on Windows, sudo-capable on Linux).

### Windows (PowerShell)

Save as `Get-ChainsawTools.ps1` and run from an **elevated PowerShell** prompt.

```powershell
<#
.SYNOPSIS
    Download and set up Chainsaw + Sigma rules for IR use.

.DESCRIPTION
    Pulls the latest Chainsaw release from WithSecureLabs and a
    baseline Sigma ruleset from SigmaHQ into your tools directory.

.PARAMETER ToolsRoot
    Root directory where tools will be installed.
    Defaults to C:\Tools

.EXAMPLE
    .\Get-ChainsawTools.ps1
    .\Get-ChainsawTools.ps1 -ToolsRoot "D:\IR\Tools"
#>

param(
    [string]$ToolsRoot = "C:\Tools"
)

$ErrorActionPreference = "Stop"

$ChainsawDir = Join-Path $ToolsRoot "chainsaw"
$SigmaDir    = Join-Path $ToolsRoot "sigma"

function Get-LatestGitHubRelease {
    param(
        [string]$Repo,
        [string]$AssetMatch
    )
    $apiUrl  = "https://api.github.com/repos/$Repo/releases/latest"
    $release = Invoke-RestMethod -Uri $apiUrl -UseBasicParsing
    $asset   = $release.assets | Where-Object { $_.name -match $AssetMatch } | Select-Object -First 1
    if (-not $asset) {
        throw "No asset matching '$AssetMatch' found in latest release of $Repo"
    }
    return $asset.browser_download_url
}

# --- Chainsaw ---
Write-Host "[*] Setting up Chainsaw in $ChainsawDir" -ForegroundColor Cyan
New-Item -ItemType Directory -Force -Path $ChainsawDir | Out-Null

$chainsawUrl = Get-LatestGitHubRelease `
    -Repo       "WithSecureLabs/chainsaw" `
    -AssetMatch "chainsaw_x86_64-pc-windows-msvc\.zip"

$zipPath = Join-Path $env:TEMP "chainsaw.zip"
Write-Host "    Downloading $chainsawUrl"
Invoke-WebRequest -Uri $chainsawUrl -OutFile $zipPath -UseBasicParsing
Expand-Archive -Path $zipPath -DestinationPath $ChainsawDir -Force
Remove-Item $zipPath

# --- Sigma rules (SigmaHQ core ruleset) ---
Write-Host "[*] Setting up Sigma rules in $SigmaDir" -ForegroundColor Cyan
New-Item -ItemType Directory -Force -Path $SigmaDir | Out-Null

$sigmaUrl = Get-LatestGitHubRelease `
    -Repo       "SigmaHQ/sigma" `
    -AssetMatch "sigma_all_rules\.zip"

$sigmaZip = Join-Path $env:TEMP "sigma_rules.zip"
Write-Host "    Downloading $sigmaUrl"
Invoke-WebRequest -Uri $sigmaUrl -OutFile $sigmaZip -UseBasicParsing
Expand-Archive -Path $sigmaZip -DestinationPath $SigmaDir -Force
Remove-Item $sigmaZip

Write-Host ""
Write-Host "[+] Done." -ForegroundColor Green
Write-Host "    Chainsaw : $ChainsawDir"
Write-Host "    Sigma    : $SigmaDir"
Write-Host ""
Write-Host "Next step — run a hunt:" -ForegroundColor Yellow
Write-Host ('  chainsaw.exe hunt "C:\IR\CASE-YYYYMMDD-001\evtx" ' +
            '--rules "' + $SigmaDir + '" ' +
            '--output "C:\IR\CASE-YYYYMMDD-001\chainsaw"')
```

---

### Linux / macOS (Bash)

Save as `get-chainsaw-tools.sh` and run with `bash get-chainsaw-tools.sh`.

```bash
#!/usr/bin/env bash
# get-chainsaw-tools.sh
# Downloads the latest Chainsaw (Linux x86_64) and SigmaHQ core ruleset.
#
# Usage:
#   bash get-chainsaw-tools.sh
#   TOOLS_ROOT=/opt/ir/tools bash get-chainsaw-tools.sh

set -euo pipefail

TOOLS_ROOT="${TOOLS\_ROOT:-$HOME/tools}"
CHAINSAW_DIR="$TOOLS_ROOT/chainsaw"
SIGMA_DIR="$TOOLS_ROOT/sigma"

# Detect OS for the right Chainsaw binary
OS="$(uname -s)"
case "$OS" in
  Linux*)   ASSET_PATTERN="chainsaw_x86_64-unknown-linux-musl\.zip" ;;
  Darwin*)  ASSET_PATTERN="chainsaw_x86_64-apple-darwin\.zip" ;;
  *)        echo "[!] Unsupported OS: $OS"; exit 1 ;;
esac

get_latest_github_release() {
  local repo="$1"
  local pattern="$2"
  curl -fsSL "https://api.github.com/repos/${repo}/releases/latest" \
    | grep "browser_download_url" \
    | grep -E "$pattern" \
    | head -1 \
    | cut -d '"' -f 4
}

# --- Chainsaw ---
echo "[*] Setting up Chainsaw in $CHAINSAW_DIR"
mkdir -p "$CHAINSAW_DIR"

CHAINSAW_URL=$(get\_latest\_github\_release "WithSecureLabs/chainsaw" "$ASSET_PATTERN")
if [[ -z "$CHAINSAW_URL" ]]; then
  echo "[!] Could not find Chainsaw release asset matching: $ASSET_PATTERN"
  exit 1
fi

echo "    Downloading $CHAINSAW_URL"
curl -fsSL "$CHAINSAW_URL" -o /tmp/chainsaw.zip
unzip -qo /tmp/chainsaw.zip -d "$CHAINSAW_DIR"
rm /tmp/chainsaw.zip
chmod +x "$CHAINSAW_DIR/chainsaw" 2>/dev/null || true

# --- Sigma rules (SigmaHQ core ruleset) ---
echo "[*] Setting up Sigma rules in $SIGMA_DIR"
mkdir -p "$SIGMA_DIR"

SIGMA_URL=$(get_latest_github_release "SigmaHQ/sigma" "sigma_all_rules\.zip")
if [[ -z "$SIGMA_URL" ]]; then
  echo "[!] Could not find Sigma rules release asset."
  exit 1
fi

echo "    Downloading $SIGMA_URL"
curl -fsSL "$SIGMA_URL" -o /tmp/sigma_rules.zip
unzip -qo /tmp/sigma_rules.zip -d "$SIGMA_DIR"
rm /tmp/sigma_rules.zip

echo ""
echo "[+] Done."
echo "    Chainsaw : $CHAINSAW_DIR"
echo "    Sigma    : $SIGMA_DIR"
echo ""
echo "Next step — run a hunt:"
echo "  $CHAINSAW_DIR/chainsaw hunt /mnt/ir/CASE-YYYYMMDD-001/evtx \\"
echo "    --rules $SIGMA_DIR \\"
echo "    --output /mnt/ir/CASE-YYYYMMDD-001/chainsaw"
```

---

## Example: hunt a folder of EVTX (Level 2)

```powershell
# Windows layout:
#   C:\IR\CASE-YYYYMMDD-001\evtx\      (raw logs)
#   C:\IR\CASE-YYYYMMDD-001\chainsaw\  (outputs)

chainsaw.exe hunt "C:\IR\CASE-YYYYMMDD-001\evtx" `
  --rules "C:\Tools\sigma" `
  --output "C:\IR\CASE-YYYYMMDD-001\chainsaw"
```

```bash
# Linux/macOS layout:
#   /mnt/ir/CASE-YYYYMMDD-001/evtx/     (raw logs)
#   /mnt/ir/CASE-YYYYMMDD-001/chainsaw/ (outputs)

~/tools/chainsaw/chainsaw hunt /mnt/ir/CASE-YYYYMMDD-001/evtx \
  --rules ~/tools/sigma \
  --output /mnt/ir/CASE-YYYYMMDD-001/chainsaw
```

## Example: focused search (concept)

Use `search` when you have a known indicator (e.g., command line fragment, domain, user).
- Keep searches narrow to reduce noise.
- Save commands used + results.

## Operational notes
- Hunting value is much higher when you have:
  - Process creation logs (Security 4688 and/or Sysmon Event ID 1)
  - PowerShell logs (Operational)
  - Adequate audit policy coverage
- Expect false positives until you tune rules for your environment.
