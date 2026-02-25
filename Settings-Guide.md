# Settings Guide

Open Settings from the menu bar dropdown (⌘,) or by clicking "Settings" in the menu.

<!-- Screenshot: Settings window overview -->
![Settings Window](images/SettingsView.png)

## General

### Startup
- **Launch at login** — Start Stasis automatically when you log in to your Mac.

### Menu Bar Icon
- **Show battery percentage** — Display the current percentage next to the battery icon in the menu bar.
- **Show battery state** — Show a charging bolt or plug icon on the battery to indicate charging state.

### Notifications
- **Disable all notifications** — Turn off all Stasis notifications.
- **Charging status changed** — Get notified when charging starts or stops (e.g., "Charging Paused — Battery has reached the charge limit of 80%").

## Dashboard

Controls which metrics appear in the menu bar dropdown. Toggle each one on or off depending on what you want to see.

### Status
- Power source
- Time until discharge / time to full
- Uptime
- Battery mode (Charging / Plugged In / Discharging)

### Battery Health
- Cycle count
- Health percentage
- Temperature

### Power
- Battery power metrics (voltage, current, wattage)
- Adapter power metrics (voltage, current, wattage)

### Visuals
- Power distribution diagram (Sankey flow visualization)

## Charging

This tab only appears in full when "Manage Charging" is enabled. Enabling it installs a privileged helper daemon — macOS will ask you to approve it in System Settings → Login Items.

### Charge Management
- **Manage charging** — Master toggle. Enables charge limit enforcement.
- **Charge limit** (50–100%) — The maximum level the battery will charge to.

### Discharge
- **Automatic discharge** — Force the system to run on battery when plugged in above the limit. Requires adapter control support.

### Sleep Prevention
- **Disable sleep until charge limit** — Keep the Mac awake (display off) while charging toward the limit. Sleep re-enables once the limit is reached or the adapter is disconnected.

### Sailing Mode
- **Enable sailing mode** — Avoid micro-charging by allowing the battery to drift within a range before resuming charging.
- **Threshold below limit** (1–20%) — How far below the limit the battery can drop before charging resumes.
- **Charging resumes at** — Shows the calculated resume percentage (limit minus threshold).

### Heat Protection
- **Enable heat protection** — Pause charging when battery temperature exceeds the threshold.
- **Temperature limit** (30–50°C) — The temperature at which charging pauses.

### MagSafe LED Control
Only visible on MacBooks with MagSafe.
- **Manage MagSafe LED** — Override the LED to reflect Stasis's charging state (green = at limit, orange = charging).
- **LED during heat protection** — Choose the LED behavior when heat protection is active: Off, Green, Orange, Blinking Orange Slow, or Blinking Orange Fast.

## Advanced

- **Use hardware percentage** — Use the raw battery percentage from the firmware instead of the macOS-calibrated value. See [Hardware Battery Percentage](Features#hardware-battery-percentage) for details.