# Installation Guide 📥

Complete guide to install MNetSpeedMeter on your Windows PC.

---

## Method 1: Quick Install (Recommended) ⚡

### Step 1: Download

1. Go to [Releases](https://github.com/YOUR_USERNAME/MNetSpeedMeter/releases)
2. Download **MNetSpeedMeter.exe** (latest version)
3. Save to any folder (e.g., Downloads)

### Step 2: First Run

1. **Double-click** `MNetSpeedMeter.exe`
2. Windows may show **security warning**
3. Click **More info** → **Run anyway**
4. App will start in system tray

### Step 3: Verify Installation

✅ Check system tray (near clock) for icon  
✅ Floating speed window should appear  
✅ Right-click icon to see menu  

**Installation Complete!** 🎉

---

## Method 2: ZIP Package Installation 📦

### Step 1: Download ZIP

1. Download **MNetSpeedMeter-v1.0-Windows.zip**
2. Extract to folder: C:\Program Files\MNetSpeedMeter



### Step 2: Create Shortcut

1. Right-click `MNetSpeedMeter.exe`
2. **Send to** → **Desktop (create shortcut)**

### Step 3: Optional - Add to Startup

1. Run the app
2. Right-click system tray icon
3. Enable **"Start with Windows"**

---

## Method 3: Build from Source 🛠️

See [Building from Source](Building-from-Source) page.

---

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **OS** | Windows 10 (1809) | Windows 11 |
| **RAM** | 50 MB | 100 MB |
| **Disk** | 10 MB | 20 MB |
| **.NET** | 6.0 Runtime | 6.0 Runtime |
| **Network** | Any adapter | Active internet |

---

## Installing .NET Runtime

If app shows ".NET not found" error:

### Auto-Download (Easy)
1. Run the app
2. Windows will prompt to download .NET
3. Click **Yes** → Auto-install

### Manual Download
1. Visit: https://dotnet.microsoft.com/download/dotnet/6.0
2. Download **.NET 6.0 Desktop Runtime**
3. Install (Next, Next, Finish)
4. Restart PC
5. Run MNetSpeedMeter again

---

## First-Time Setup Wizard

After installation:

### Step 1: Welcome Screen
- Click **Get Started**

### Step 2: Permissions
- Allow network monitoring
- Allow registry access (for auto-start)

### Step 3: Position Window
- Drag speed window to preferred location
- Double-click to hide if needed

### Step 4: Configure Settings
- Right-click icon → **Settings**
- Set update interval (default: 1 second)
- Enable/disable alerts

---

## Updating to New Version

### Automatic Update (Coming in v1.1)
App will notify when update available.

### Manual Update
1. Download new version
2. Close old app (Right-click → Exit)
3. Replace old EXE with new one
4. Run new version

**Settings preserved automatically!**

---

## Uninstallation

### Method 1: Quick Uninstall
1. Right-click tray icon → **Exit**
2. Delete `MNetSpeedMeter.exe`

### Method 2: Complete Removal
1. Exit the app
2. Delete app folder
3. (Optional) Remove registry entry:

Win + R → regedit
Navigate to:
HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
Delete: MNetSpeedMeter



---

## Portable Installation

MNetSpeedMeter is **fully portable**!

### USB Drive Installation
1. Copy `MNetSpeedMeter.exe` to USB drive
2. Run directly from USB
3. No installation needed

### Multiple PCs
- Same EXE works on all Windows 10/11 PCs
- Settings stored locally (not portable)

---

## Troubleshooting Installation

### Issue: "Windows protected your PC"

**Solution:**
1. Click "More info"
2. Click "Run anyway"




This is normal for unsigned apps.

### Issue: ".NET not found"

**Solution:**
Install .NET 6.0 Runtime (see above)

### Issue: "Access denied"

**Solution:**
1. Right-click EXE
2. Properties → Unblock
3. Apply → OK


### Issue: App won't start

**Solution:**
* Check Task Manager (Ctrl+Shift+Esc)
* Kill any "MNetSpeedMeter" process
* Try again


---

## Next Steps

- [Quick Start Tutorial](Quick-Start-Tutorial)
- [Features Overview](Features-Overview)
- [Settings Configuration](Settings-Configuration)

---

**Need help?** [Ask in Discussions](https://github.com/YOUR_USERNAME/MNetSpeedMeter/discussions)