# Features Overview ✨

Complete list of all MNetSpeedMeter features.

---

## 🖥️ Real-Time Monitoring

### Live Speed Display

**What it does:**
- Shows current download and upload speeds
- Updates every 0.5, 1, or 2 seconds (configurable)
- Displays in B/s, KB/s, MB/s, or GB/s automatically

**How to use:**
1. Speed shows in floating window
2. Green = Download, Orange = Upload
3. Hover over tray icon for tooltip

**Example:**
↓ 5.25 MB/s (Download)
↑ 856 KB/s (Upload)




---

### Floating Speed Window

**Features:**
- ✅ Always on top of other windows
- ✅ Draggable to any position
- ✅ Semi-transparent background
- ✅ Auto-hide on double-click
- ✅ Minimal design

**Controls:**
- **Drag:** Click and hold to move
- **Double-click:** Hide window
- **Right-click:** (Future) Quick settings

**Customization:**
- Position: Drag anywhere
- Visibility: Toggle from tray menu
- Opacity: (Coming in v1.1)

---

### Color-Coded System Tray Icon

**Color Meanings:**

| Color | Speed Range | Status |
|-------|-------------|--------|
| 🟢 **Green** | > 1 MB/s | Fast - Excellent |
| 🟡 **Yellow** | 100 KB/s - 1 MB/s | Medium - Good |
| 🔴 **Red** | 1 KB/s - 100 KB/s | Slow - Poor |
| ⚫ **Gray** | 0 B/s | Idle - No activity |

**Icon Updates:**
- Changes color every refresh interval
- Smooth transitions
- Always visible in system tray

---

## ⚙️ Customization

### Settings Panel

Access: **Right-click icon → Settings**

#### Update Interval

Choose refresh speed:
- **Fast (0.5 seconds)** - Real-time updates
- **Normal (1 second)** - Balanced (default)
- **Slow (2 seconds)** - Battery saving

**Recommendation:**
- Gaming/Streaming: Fast
- General use: Normal
- Laptop on battery: Slow

#### Display Options

Toggle what to show:
- ✅ Show Download Speed
- ✅ Show Upload Speed

**Examples:**
Both enabled: ↓ 5 MB/s ↑ 200 KB/s
Download only: ↓ 5 MB/s
Upload only: ↑ 200 KB/s



## 📊 Statistics & Tracking

### Session Statistics

View: **Right-click icon → Statistics**

**Tracked Data:**
- ⏱️ **Session Duration** - Time since app started
- 📥 **Total Downloaded** - All data received
- 📤 **Total Uploaded** - All data sent
- 📊 **Total Data** - Combined usage
- 📈 **Average Download** - Per second average
- 📉 **Average Upload** - Per second average

**Example Display:**
════════════════════════════════
SESSION STATISTICS
════════════════════════════════

⏱️ Duration: 02:45:30

📥 Total Downloaded: 2.5 GB
📤 Total Uploaded: 450 MB
📊 Total Data: 2.95 GB

────────────────────────────────
AVERAGE SPEEDS
────────────────────────────────

📥 Avg Download: 2.8 MB/s
📤 Avg Upload: 512 KB/s



### Reset Statistics

**How to reset:**
1. Open Statistics window
2. Click "Yes" when asked to reset
3. Confirmation dialog appears

**What resets:**
- Total data counters
- Session start time
- Average calculations

**What doesn't reset:**
- App settings
- Window position
- Auto-start preference

---

## 🔔 Smart Alerts

### Speed Threshold Alerts

**Slow Speed Alert:**
- Triggers when: Download < 50 KB/s
- Notification: "⚠️ Slow Speed Alert"
- Cooldown: 30 seconds

**Fast Speed Alert:**
- Triggers when: Download > 5 MB/s
- Notification: "🚀 High Speed Alert"
- Cooldown: 30 seconds

### Alert Settings

**Configure:**
- Enable/Disable in Settings panel
- Thresholds (customizable in v1.1)
- Sound (coming in v2.0)

**Notification Types:**
- Windows Toast Notification
- Balloon tip from system tray
- (Future) Sound alerts

---

## 🚀 Convenience Features

### Auto-Start with Windows

**Enable:**
1. Right-click icon
2. Check **"Start with Windows"**

**What happens:**
- App launches on Windows login
- Runs minimized to tray
- No splash screen

**Disable:**
- Uncheck the same option

**Technical:**
- Uses Windows Registry
- Location: `HKCU\...\Run`
- Can be removed anytime

### Right-Click Context Menu

**Menu Items:**

| Option | Description |
|--------|-------------|
| **About** | Version info & credits |
| **Settings** | Open settings panel |
| **Statistics** | View data usage |
| **Show Speed Window** | Toggle floating window |
| **Start with Windows** | Auto-start toggle |
| **Exit** | Close application |

**Shortcuts:**
- Double-click icon: Show/hide window
- Right-click icon: Open menu

---

## 🎯 Advanced Features

### Multi-Network Adapter Support

**Monitors:**
- ✅ WiFi connections
- ✅ Ethernet (LAN)
- ✅ VPN tunnels
- ✅ Mobile hotspot
- ✅ Virtual adapters

**Combines:**
- All active adapters into one speed
- Automatic detection
- No configuration needed

### Low Resource Usage

**Performance:**
- CPU: < 1% (on modern PCs)
- RAM: ~30-50 MB
- Disk: 0 MB (no writing)
- Network: Read-only monitoring

**Battery Friendly:**
- Minimal impact on laptops
- Sleep mode compatible
- No background downloads

---

## 🔜 Upcoming Features

### Planned for v1.1
- [ ] Save window position
- [ ] Export statistics to CSV
- [ ] Custom alert thresholds
- [ ] Dark theme

### Planned for v2.0
- [ ] Real-time graph
- [ ] Network adapter selection
- [ ] Sound alerts
- [ ] Bandwidth limits

See full [Roadmap](Roadmap)

---

## Feature Comparison

### vs Other Tools

| Feature | MNetSpeedMeter | NetSpeedMonitor | NetWorx |
|---------|----------------|-----------------|---------|
| **Free** | ✅ | ✅ | ❌ (Paid) |
| **Open Source** | ✅ | ❌ | ❌ |
| **Floating Window** | ✅ | ❌ | ✅ |
| **Color Icon** | ✅ | ❌ | ❌ |
| **Statistics** | ✅ | ✅ | ✅ |
| **Alerts** | ✅ | ❌ | ✅ |
| **Modern UI** | ✅ | ❌ | ✅ |
| **Resource Usage** | Low | Low | Medium |

---

## Keyboard Shortcuts

See [Keyboard Shortcuts](Keyboard-Shortcuts) page.

---

**Next:** [How to Use](How-to-Use)

**Back:** [Home](Home)
