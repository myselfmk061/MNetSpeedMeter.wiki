# Frequently Asked Questions (FAQ) ❓

Common questions and answers about MNetSpeedMeter.

---

## General Questions

### What is MNetSpeedMeter?

MNetSpeedMeter is a free, open-source Windows application that displays your internet upload and download speeds in real-time. It features a floating speed window, system tray integration, and comprehensive statistics tracking.

### Is it really free?

**Yes!** Completely free with:
- ✅ No ads
- ✅ No subscriptions
- ✅ No hidden costs
- ✅ No data collection
- ✅ Open source code

### What makes it different from other speed monitors?

**Unique features:**
- Floating always-on-top window
- Color-coded system tray icon
- Modern, clean interface
- Lightweight (< 50 MB RAM)
- Fully open source
- Active development

---

## Installation & Setup

### Q: What are the system requirements?

**Minimum:**
- Windows 10 (version 1809 or later)
- .NET 6.0 Runtime
- 50 MB RAM
- 10 MB disk space

**Recommended:**
- Windows 11
- 100 MB RAM available

### Q: Do I need to install anything?

**No installation needed!**
- Portable EXE file
- Run from anywhere
- Optional: .NET 6.0 Runtime (auto-downloads)

### Q: Why does Windows show a security warning?

**This is normal** because:
- App is not digitally signed (costs $300/year)
- Open source apps often show this
- Code is 100% safe and viewable on GitHub

**Solution:**
1. Click **"More info"**
2. Click **"Run anyway"**

### Q: How do I uninstall it?

**Simple:**
1. Right-click tray icon → Exit
2. Delete `MNetSpeedMeter.exe`

**Complete removal:**
- Also remove registry entry (if auto-start was enabled)
- See [Installation Guide](Installation-Guide#uninstallation)

---

## Usage Questions

### Q: Where is the app after I run it?

**Location:**
- System tray (near clock, bottom-right)
- Look for up arrow (^) to show hidden icons
- Floating speed window on screen

### Q: How do I access settings?

**Right-click** the system tray icon → **Settings**

### Q: Can I move the speed window?

**Yes!**
- Click and drag anywhere
- Position not saved (coming in v1.1)

### Q: How do I hide the floating window?

**Two ways:**
1. Double-click on the window
2. Right-click icon → Uncheck "Show Speed Window"

### Q: How accurate are the speeds?

**Very accurate!**
- Uses Windows built-in network statistics
- Same data source as Task Manager
- Updates every 0.5-2 seconds (your choice)

---

## Features Questions

### Q: Does it work with WiFi and Ethernet?

**Yes!** Monitors all network adapters:
- ✅ WiFi
- ✅ Ethernet (LAN)
- ✅ VPN
- ✅ Mobile hotspot
- ✅ All virtual adapters

### Q: Can it monitor VPN speed?

**Yes!** VPN traffic is automatically included in the speed calculations.

### Q: Does it track data usage over time?

**Currently:**
- Session statistics (since app started)
- Total downloaded/uploaded
- Average speeds

**Coming in v1.1:**
- Daily/weekly/monthly tracking
- Export to CSV

### Q: Can I see historical data?

**Not yet.** Coming in version 2.0:
- 7-day history
- 30-day history
- Graphs and charts

### Q: Does it alert me about slow speeds?

**Yes!**
- Enable in Settings → Speed Alerts
- Notifies when < 50 KB/s (slow)
- Notifies when > 5 MB/s (fast)
- 30-second cooldown between alerts

---

## Technical Questions

### Q: Does it collect my data?

**NO!** 
- 100% offline operation
- No telemetry
- No analytics
- No internet connection required (except for monitoring)
- Open source - verify yourself!

### Q: How much RAM/CPU does it use?

**Very lightweight:**
- RAM: 30-50 MB
- CPU: < 1% (on modern PCs)
- Disk: 0 MB (read-only)
- Network: Passive monitoring only

### Q: Does it slow down my internet?

**No!**
- Monitoring only (read-only)
- No data sent/received by the app
- Zero network overhead

### Q: Can I run multiple instances?

**Not recommended.** Multiple instances will:
- Show same speeds
- Waste resources
- May cause conflicts

### Q: Does it work on battery power?

**Yes!**
- Battery-friendly design
- Minimal CPU usage
- Use "Slow (2s)" refresh rate to save more battery

---

## Compatibility Questions

### Q: Does it work on Windows 7/8?

**Currently: No.**
- Requires Windows 10 (1809+) or Windows 11
- .NET 6.0 not available on Windows 7/8

**Workaround:**
- Consider upgrading to Windows 10/11
- Or use alternative tools for older Windows

### Q: Does it work on Mac/Linux?

**No.**
- Windows-only application
- Uses Windows-specific APIs
- No plans for Mac/Linux ports

### Q: Can I use it on ARM Windows?

**Not tested.**
- Should work (ARM64 .NET support)
- Please report if you try!

### Q: Does it work in Windows safe mode?

**Probably not.**
- Network drivers may be limited
- .NET runtime may not load

---

## Troubleshooting

### Q: App won't start - what to do?

**Try these:**
1. Install .NET 6.0 Runtime
2. Run as Administrator (right-click → Run as admin)
3. Check antivirus didn't block it
4. Restart Windows

See [Troubleshooting](Troubleshooting) page.

### Q: Speed shows 0 B/s but internet works?

**Possible causes:**
1. App just started (wait 1-2 seconds)
2. No active data transfer
3. Download something to test

### Q: Speeds seem wrong?

**Check:**
- Other speed test tools (speedtest.net)
- Task Manager (Performance → Network)
- Windows may cache downloads

**Note:**
- Speed test servers show different results
- Real-time usage varies constantly

### Q: Window disappeared - how to get it back?

**Solution:**
Right-click tray icon → Check "Show Speed Window"

### Q: Tray icon not showing?

**Check:**
1. Taskbar up arrow (^) for hidden icons
2. Task Manager - is app running?
3. Windows Settings → Taskbar → Other system tray icons

---

## Privacy & Security

### Q: Is my browsing history tracked?

**No!**
- Only total bytes in/out monitored
- No URL tracking
- No website logging
- No packet inspection

### Q: Can it see my passwords?

**Absolutely not!**
- Read-only network statistics
- No access to actual data
- No packet sniffing
- No keylogging

### Q: Is the code safe?

**Yes!**
- Fully open source on GitHub
- Review the code yourself
- No obfuscation
- Community verified

---

## Updates & Support

### Q: How do I update?

**Currently manual:**
1. Download new version
2. Replace old EXE

**Auto-update coming in v1.1**

### Q: How often are updates released?

**Current plan:**
- Major updates: Every 2-3 months
- Bug fixes: As needed
- Feature requests: Based on feedback

### Q: Where do I report bugs?

**GitHub Issues:**
https://github.com/myselfmk061/MNetSpeedMeter/issues

### Q: Can I request features?

**Yes!**
- GitHub Discussions
- GitHub Issues
- Email (in README)

See [Contributing Guide](Contributing-Guide)

---

## Advanced Questions

### Q: Can I use it in commercial environments?

**Yes!**
- MIT License = Commercial use allowed
- Free for personal and business use
- No attribution required (but appreciated!)

### Q: Can I modify the source code?

**Absolutely!**
- Open source (MIT License)
- Fork on GitHub
- Submit pull requests
- Create your own version

### Q: Can I integrate it into my app?

**Yes!**
- MIT License allows this
- Credit appreciated but not required
- See [API Documentation](API-Documentation)

### Q: Command line options?

**Not yet.** Planned for v2.0:
```bash
MNetSpeedMeter.exe --minimized
MNetSpeedMeter.exe --no-window
MNetSpeedMeter.exe --interval 500


Still Have Questions?
Ask here:

💬 [GitHub Discussions](https://github.com/myselfmk061/MNetSpeedMeter/discussions)
🐛 [GitHub Issues](https://github.com/myselfmk061/MNetSpeedMeter/issues)
📧 Email: myselfmk061+github@gmail.com.com
Response time: Usually within 24 hours



Last Updated: 2026

[← Back to Home]





---

## Remaining Wiki Pages (Quick Templates)

### 6. Troubleshooting Page

**Title:** `Troubleshooting`

```markdown
# Troubleshooting Guide 🔧

Common issues and solutions.

## Installation Issues

### Windows SmartScreen Warning
**Solution:** Click "More info" → "Run anyway"

### .NET Not Found
**Solution:** Download .NET 6.0 Runtime

### Access Denied
**Solution:** Run as Administrator

## Runtime Issues

### App Won't Start
1. Check Task Manager
2. Kill existing process
3. Restart app

### Tray Icon Missing
1. Check hidden icons (up arrow)
2. Enable in Windows Settings

### Speed Shows 0
1. Wait 2 seconds for initialization
2. Check internet connection
3. Try downloading something

[← Back to Home](Home)