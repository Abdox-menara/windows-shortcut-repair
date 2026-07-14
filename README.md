# Windows Shortcut Repair

> Fix broken Windows shortcuts with missing icons in seconds.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1+-blue.svg)
![Windows](https://img.shields.io/badge/Windows-10/11-0078d4.svg)

## Problem

After installing applications (especially Electron apps like OpenCode, VS Code, Discord), shortcuts often show generic Windows icons instead of the app's icon. This happens because the `.lnk` file's icon path is empty.

```
TargetPath: C:\Users\...\OpenCode.exe     ← Working
IconLocation: ,0                           ← BROKEN (empty path)
```

## Solution

This tool scans and fixes all broken shortcuts across:
- Desktop
- Start Menu
- Taskbar
- Custom folders

## Quick Start

### GUI Mode
```powershell
.\Repair-Shortcuts.ps1 -GUI
```

![GUI Preview](https://via.placeholder.com/800x400?text=GUI+Preview)

### CLI Mode
```powershell
# Scan only
.\Repair-Shortcuts.ps1 -ScanOnly

# Fix all broken shortcuts
.\Repair-Shortcuts.ps1

# Fix with backup
.\Repair-Shortcuts.ps1 -Backup

# Export report
.\Repair-Shortcuts.ps1 -Export "report.html"
```

## Features

| Feature | Description |
|---------|-------------|
| GUI Mode | Visual interface with real-time scanning |
| CLI Mode | Automation-friendly command line |
| Backup | Create backups before fixing |
| Export | CSV, JSON, HTML reports |
| Monitor | Watch for new shortcuts |
| Pattern | Filter by name pattern |
| Multi-folder | Scan multiple locations |

## Installation

### Option 1: Download
1. Download `Repair-Shortcuts.ps1`
2. Right-click → "Run with PowerShell"

### Option 2: Clone
```powershell
git clone https://github.com/Abdox-menara/windows-shortcut-repair.git
cd windows-shortcut-repair
.\Repair-Shortcuts.ps1 -GUI
```

### Option 3: Save to PATH
```powershell
# Add to your PowerShell profile
Copy-Item Repair-Shortcuts.ps1 "$env:USERPROFILE\Documents\WindowsPowerShell\"
```

## Usage Examples

### Fix Electron App Icons
```powershell
# OpenCode
.\Repair-Shortcuts.ps1 -Pattern "opencode" -FixExePath "C:\Path\To\OpenCode.exe"

# VS Code
.\Repair-Shortcuts.ps1 -Pattern "code" -FixExePath "C:\Path\To\Code.exe"
```

### System Health Check
```powershell
# Daily scan with HTML report
.\Repair-Shortcuts.ps1 -ScanOnly -Export "health-$(Get-Date -Format 'yyyyMMdd').html"
```

### Scheduled Task
```powershell
# Create daily task
$action = New-ScheduledTaskAction -Execute "powershell.exe" `
    -Argument "-File C:\scripts\Repair-Shortcuts.ps1 -ScanOnly -Export C:\reports\shortcuts.html"
$trigger = New-ScheduledTaskTrigger -Daily -At 9am
Register-ScheduledTask -TaskName "ShortcutRepair" -Action $action -Trigger $trigger
```

### Monitor Mode
```powershell
# Watch and auto-fix new shortcuts
.\Repair-Shortcuts.ps1 -Monitor -Interval 300
```

## Export Formats

### CSV (Excel)
```powershell
.\Repair-Shortcuts.ps1 -Export "report.csv"
```

### JSON (API)
```powershell
.\Repair-Shortcuts.ps1 -Export "report.json"
```

### HTML (Visual)
```powershell
.\Repair-Shortcuts.ps1 -Export "report.html"
```

## How It Works

1. **Scan** — Enumerates `.lnk` files in specified folders
2. **Detect** — Checks `IconLocation` for empty paths
3. **Fix** — Updates icon path to point to the executable
4. **Verify** — Confirms fix was applied successfully

## Windows Shortcut Structure

| Property | Description |
|----------|-------------|
| `TargetPath` | The .exe or file to open |
| `IconLocation` | Format: `path,index` |
| `WorkingDirectory` | Starting folder |
| `Arguments` | Command-line arguments |
| `Description` | Tooltip text |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Icon still missing | Restart Explorer or logout/login |
| Permission denied | Run as admin or fix user shortcuts only |
| GUI not loading | Ensure .NET Framework 4.5+ |
| Wrong icon fixed | Use `-Backup` to restore |

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License - see [LICENSE](LICENSE) for details.

## Acknowledgments

- Built for OpenCode Desktop icon fix
- Inspired by Windows shortcut quirks
- PowerShell COM automation

---

**Found this useful?** Star the repo and share it!
