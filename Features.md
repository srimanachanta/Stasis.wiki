<html><head></head><body><h1>Features</h1>
<ul>
<li><a href="#charge-limit">Charge Limit</a></li>
<li><a href="#automatic-discharge">Automatic Discharge</a></li>
<li><a href="#sailing-mode">Sailing Mode</a></li>
<li><a href="#heat-protection">Heat Protection</a></li>
<li><a href="#sleep-prevention">Sleep Prevention</a></li>
<li><a href="#charge-limit-override">Charge Limit Override</a></li>
<li><a href="#force-discharge">Force Discharge</a></li>
<li><a href="#magsafe-led-control">MagSafe LED Control</a></li>
<li><a href="#real-time-power-dashboard">Real-Time Power Dashboard</a></li>
<li><a href="#power-flow-visualization">Power Flow Visualization</a></li>
<li><a href="#hardware-battery-percentage">Hardware Battery Percentage</a></li>
<li><a href="#menu-bar-icon">Menu Bar Icon</a></li>
</ul>
<hr>
<h2>Charge Limit</h2>
<p>Set a maximum charge level (50–100%) to reduce long-term battery wear. When the limit is reached, Stasis inhibits charging at the hardware level — your MacBook stays plugged in and draws power from the adapter, but the battery stops charging. This persists through sleep.</p>
<h3>What charge limit should I set?</h3>
<p>There's no single perfect number, but research consistently shows that keeping lithium-ion batteries between 50–80% significantly extends their lifespan. 80% is a good default that balances longevity with usable capacity. 50% is more aggressive and better for batteries that stay plugged in for weeks at a time.</p>
<h3>Example</h3>
<p>Your MacBook is at 65% and plugged in. You set the charge limit to 80%. Stasis lets the battery charge normally until it hits 80%, then pauses charging. Your MacBook continues running on adapter power alone.</p>
&lt;!-- Screenshot: Settings window showing the charge limit slider set to 80% --&gt;
<p><img src="images/ChargeLimitSetting.png" alt="Charge Limit Setting"></p>
<hr>
<h2>Automatic Discharge</h2>
<p>When enabled, Stasis forces your MacBook to run on battery power (even while plugged in) if the current charge is above the limit. Once the battery drops to your charge limit, Stasis stops discharging and switches back to adapter power.</p>
<p>This eliminates the need to manually unplug your MacBook when you want to bring the battery down to your target level.</p>
<h3>Example</h3>
<p>Your MacBook is at 95% and your charge limit is set to 80%. You plug in and enable Automatic Discharge. Stasis internally disconnects the charger, and the battery drains down to 80% while the MacBook stays plugged in. Once 80% is reached, charging is paused and the MacBook runs directly from the adapter.</p>
<hr>
<h2>Sailing Mode</h2>
<p>Without Sailing Mode, Stasis would constantly toggle charging on and off as the battery hovers around the limit — the battery hits 80%, charging pauses, then a brief power spike drops it to 79%, charging resumes, and the cycle repeats. This "micro-charging" adds unnecessary wear.</p>
<p>Sailing Mode avoids this by holding the battery at your target level using adapter power and only resuming charging when the battery drops a configurable amount (1–20%) below the limit. The threshold controls how far the battery can drift before Stasis starts charging again.</p>
<h3>Example</h3>
<p>Your charge limit is 80% and the sailing threshold is 5%. The battery reaches 80% and Stasis pauses charging. Over the course of a few hours, small power spikes cause the battery to drift down to 77%. Since 77% is still above 75% (the resume point), Stasis keeps charging paused. If the battery eventually hits 75% — say you briefly unplug and use a few percent — Stasis resumes charging up to 80%.</p>
<hr>
<h2>Heat Protection</h2>
<p>Charging a hot battery accelerates degradation. Heat Protection automatically pauses charging when the battery temperature exceeds a configurable threshold (30–50°C), regardless of the current charge level. Charging resumes once the battery cools down.</p>
<p>This is especially useful during heavy workloads where the CPU/GPU generates significant heat that also warms the battery.</p>
<h3>What temperature limit should I set?</h3>
<p>Apple recommends avoiding ambient temperatures above 35°C. A limit of 35–40°C for battery temperature is a reasonable starting point. Lower is more conservative but may interrupt charging more frequently depending on your workload and environment.</p>
<h3>Example</h3>
<p>Your MacBook is charging at 60% toward a limit of 80%. You start a demanding video export, and the battery temperature climbs to 42°C. With Heat Protection set to 40°C, Stasis immediately pauses charging. Once the battery cools below 40°C, charging resumes automatically.</p>
<hr>
<h2>Sleep Prevention</h2>
<p>By default, macOS puts your MacBook to sleep when you close the lid. While asleep, Stasis can't manage charging, so the battery may charge to 100%.</p>
<p>When Sleep Prevention is enabled, Stasis keeps your MacBook awake (with the display off) until the charge limit is reached. Once the limit is hit, or if you unplug the adapter, sleep is re-enabled and your MacBook goes to sleep normally.</p>
<h3>Example</h3>
<p>Your MacBook is at 60% with a charge limit of 80%. You enable Sleep Prevention and close the lid. The MacBook stays awake with the display off, charging until it reaches 80%. At that point, Stasis releases the sleep prevention and the MacBook goes to sleep at exactly 80%. When you open it the next morning, the battery is still at 80%.</p>
<hr>
<h2>Charge Limit Override</h2>
<p>Sometimes you need a full charge — a long flight, a full day of meetings, etc. Charge Limit Override temporarily sets the limit to 100% without changing your normal settings. Toggle it from the menu bar dropdown. Once you disable it, your normal charge limit resumes.</p>
<h3>Example</h3>
<p>Your normal charge limit is 80% and you're at 80%. You have a cross-country flight tomorrow. You toggle Charge Limit Override on from the menu, and your MacBook charges to 100%. After you land and plug in, you toggle it off, and the charge limit returns to 80%.</p>
<hr>
<h2>Force Discharge</h2>
<p>Force Discharge runs your MacBook on battery power while plugged in, regardless of charge limit settings. This is useful for draining the battery quickly to a lower level — for instance, if you want to bring it down before a calibration or storage period.</p>
<p>Toggle it from the menu bar dropdown. It cannot be active at the same time as Charge Limit Override.</p>
<hr>
<h2>MagSafe LED Control</h2>
<p>On supported MacBooks, Stasis overrides the MagSafe LED to reflect your actual charging state:</p>

LED Color | Meaning
-- | --
Green | At or above the charge limit — charging is paused
Orange | Actively charging toward the limit


<p>Power metrics (voltage, current, wattage) are polled at 1-second intervals only while the menu is open, so the app has near-zero resource usage when the menu is closed.</p>
&lt;!-- Screenshot: Menu bar dropdown with all metrics visible --&gt;
<p><img src="images/PowerDashboard.png" alt="Power Dashboard"></p>
<hr>
<h2>Power Flow Visualization</h2>
<p>A Sankey diagram in the menu shows how power flows through your system in real time — from adapter and battery to system load. At a glance, you can see whether your MacBook is charging, discharging, or running on pass-through power, and how many watts are going where.</p>
&lt;!-- Screenshot: Sankey diagram showing adapter power splitting to battery charging and system --&gt;
<p><img src="images/PowerSankeyView.png" alt="Power Flow Diagram"></p>
<h3>Reading the Diagram</h3>
<ul>
<li><strong>Left side</strong> shows the power sources (adapter, battery, or both)</li>
<li><strong>Right side</strong> shows the destinations (system load, battery charging)</li>
<li>The width of each flow is proportional to the power (watts) flowing through it</li>
</ul>
<h3>Common Scenarios</h3>
<p><strong>Charging:</strong> The adapter icon appears on the left. Power flows to both the battery (charging) and the system (running your MacBook).</p>
<p><strong>At charge limit:</strong> The adapter icon on the left, the system on the right. All power goes to the system; the battery is idle.</p>
<p><strong>On battery:</strong> The battery icon on the left, the system on the right. All power comes from the battery.</p>
<p><strong>Underpowered charger:</strong> Both adapter and battery appear on the left. The charger can't supply enough power alone, so the battery supplements it.</p>
<hr>
<h2>Hardware Battery Percentage</h2>
<p>The battery percentage shown by macOS is not the raw value from the battery management system — it's calibrated, and typically differs by 2–7%. When Hardware Battery Percentage is enabled, Stasis uses the raw value from the firmware for all features, including the charge limit, sailing mode, and dashboard display.</p>
<h3>Which should I use?</h3>
<p>Hardware Battery Percentage is more accurate and makes charge management more precise. The macOS percentage is what you see everywhere else in the system, so it may be more intuitive. Either works fine; it's a matter of preference.</p>
<h3>Example</h3>
<p>Hardware Battery Percentage is off. Your charge limit is set to 80%, and macOS shows 80%. The hardware value is actually ~77%. If you enable Hardware Battery Percentage, the display drops to 77%, and Stasis charges a bit more to reach a true 80%.</p>
<hr>
<h2>Menu Bar Icon</h2>
<p>Stasis replaces the default macOS battery icon with its own, showing:</p>
<ul>
<li>A battery fill indicator proportional to your current charge</li>
<li>An optional percentage readout next to the icon</li>
<li>A charging bolt (⚡) when charging, or a plug icon when plugged in but not charging</li>
<li>A red fill when the battery drops below 10%</li>
</ul>
<p>Both the percentage and the state icon are toggleable in <a>Settings</a>.</p>
&lt;!-- Screenshot: Close-up of the menu bar icon in various states (charging, plugged in, discharging, low battery) --&gt;
<p><img src="images/MenuBarIcons.png" alt="Menu Bar Icon States"></p></body></html># Features

- [[Charge Limit](https://github.com/srimanachanta/Stasis/wiki/_new#charge-limit)](#charge-limit)
- [[Automatic Discharge](https://github.com/srimanachanta/Stasis/wiki/_new#automatic-discharge)](#automatic-discharge)
- [[Sailing Mode](https://github.com/srimanachanta/Stasis/wiki/_new#sailing-mode)](#sailing-mode)
- [[Heat Protection](https://github.com/srimanachanta/Stasis/wiki/_new#heat-protection)](#heat-protection)
- [[Sleep Prevention](https://github.com/srimanachanta/Stasis/wiki/_new#sleep-prevention)](#sleep-prevention)
- [[Charge Limit Override](https://github.com/srimanachanta/Stasis/wiki/_new#charge-limit-override)](#charge-limit-override)
- [[Force Discharge](https://github.com/srimanachanta/Stasis/wiki/_new#force-discharge)](#force-discharge)
- [[MagSafe LED Control](https://github.com/srimanachanta/Stasis/wiki/_new#magsafe-led-control)](#magsafe-led-control)
- [[Real-Time Power Dashboard](https://github.com/srimanachanta/Stasis/wiki/_new#real-time-power-dashboard)](#real-time-power-dashboard)
- [[Power Flow Visualization](https://github.com/srimanachanta/Stasis/wiki/_new#power-flow-visualization)](#power-flow-visualization)
- [[Hardware Battery Percentage](https://github.com/srimanachanta/Stasis/wiki/_new#hardware-battery-percentage)](#hardware-battery-percentage)
- [[Menu Bar Icon](https://github.com/srimanachanta/Stasis/wiki/_new#menu-bar-icon)](#menu-bar-icon)

---

## Charge Limit

Set a maximum charge level (50–100%) to reduce long-term battery wear. When the limit is reached, Stasis inhibits charging at the hardware level — your MacBook stays plugged in and draws power from the adapter, but the battery stops charging. This persists through sleep.

### What charge limit should I set?

There's no single perfect number, but research consistently shows that keeping lithium-ion batteries between 50–80% significantly extends their lifespan. 80% is a good default that balances longevity with usable capacity. 50% is more aggressive and better for batteries that stay plugged in for weeks at a time.

### Example

Your MacBook is at 65% and plugged in. You set the charge limit to 80%. Stasis lets the battery charge normally until it hits 80%, then pauses charging. Your MacBook continues running on adapter power alone.

<!-- Screenshot: Settings window showing the charge limit slider set to 80% -->
![Charge Limit Setting](images/ChargeLimitSetting.png)

---

## Automatic Discharge

When enabled, Stasis forces your MacBook to run on battery power (even while plugged in) if the current charge is above the limit. Once the battery drops to your charge limit, Stasis stops discharging and switches back to adapter power.

This eliminates the need to manually unplug your MacBook when you want to bring the battery down to your target level.

### Example

Your MacBook is at 95% and your charge limit is set to 80%. You plug in and enable Automatic Discharge. Stasis internally disconnects the charger, and the battery drains down to 80% while the MacBook stays plugged in. Once 80% is reached, charging is paused and the MacBook runs directly from the adapter.

---

## Sailing Mode

Without Sailing Mode, Stasis would constantly toggle charging on and off as the battery hovers around the limit — the battery hits 80%, charging pauses, then a brief power spike drops it to 79%, charging resumes, and the cycle repeats. This "micro-charging" adds unnecessary wear.

Sailing Mode avoids this by holding the battery at your target level using adapter power and only resuming charging when the battery drops a configurable amount (1–20%) below the limit. The threshold controls how far the battery can drift before Stasis starts charging again.

### Example

Your charge limit is 80% and the sailing threshold is 5%. The battery reaches 80% and Stasis pauses charging. Over the course of a few hours, small power spikes cause the battery to drift down to 77%. Since 77% is still above 75% (the resume point), Stasis keeps charging paused. If the battery eventually hits 75% — say you briefly unplug and use a few percent — Stasis resumes charging up to 80%.

---

## Heat Protection

Charging a hot battery accelerates degradation. Heat Protection automatically pauses charging when the battery temperature exceeds a configurable threshold (30–50°C), regardless of the current charge level. Charging resumes once the battery cools down.

This is especially useful during heavy workloads where the CPU/GPU generates significant heat that also warms the battery.

### What temperature limit should I set?

Apple recommends avoiding ambient temperatures above 35°C. A limit of 35–40°C for battery temperature is a reasonable starting point. Lower is more conservative but may interrupt charging more frequently depending on your workload and environment.

### Example

Your MacBook is charging at 60% toward a limit of 80%. You start a demanding video export, and the battery temperature climbs to 42°C. With Heat Protection set to 40°C, Stasis immediately pauses charging. Once the battery cools below 40°C, charging resumes automatically.

---

## Sleep Prevention

By default, macOS puts your MacBook to sleep when you close the lid. While asleep, Stasis can't manage charging, so the battery may charge to 100%.

When Sleep Prevention is enabled, Stasis keeps your MacBook awake (with the display off) until the charge limit is reached. Once the limit is hit, or if you unplug the adapter, sleep is re-enabled and your MacBook goes to sleep normally.

### Example

Your MacBook is at 60% with a charge limit of 80%. You enable Sleep Prevention and close the lid. The MacBook stays awake with the display off, charging until it reaches 80%. At that point, Stasis releases the sleep prevention and the MacBook goes to sleep at exactly 80%. When you open it the next morning, the battery is still at 80%.

---

## Charge Limit Override

Sometimes you need a full charge — a long flight, a full day of meetings, etc. Charge Limit Override temporarily sets the limit to 100% without changing your normal settings. Toggle it from the menu bar dropdown. Once you disable it, your normal charge limit resumes.

### Example

Your normal charge limit is 80% and you're at 80%. You have a cross-country flight tomorrow. You toggle Charge Limit Override on from the menu, and your MacBook charges to 100%. After you land and plug in, you toggle it off, and the charge limit returns to 80%.

---

## Force Discharge

Force Discharge runs your MacBook on battery power while plugged in, regardless of charge limit settings. This is useful for draining the battery quickly to a lower level — for instance, if you want to bring it down before a calibration or storage period.

Toggle it from the menu bar dropdown. It cannot be active at the same time as Charge Limit Override.

---

## MagSafe LED Control

On supported MacBooks, Stasis overrides the MagSafe LED to reflect your actual charging state:

| LED Color | Meaning |
|---|---|
| **Green** | At or above the charge limit — charging is paused |
| **Orange** | Actively charging toward the limit |

During Heat Protection, you can configure the LED to show off, green, orange, or blinking orange — so you know at a glance whether heat protection is active.

### Supported MacBooks

MagSafe LED Control works on MacBooks with a MagSafe 3 connector (MacBook Pro 14"/16" 2021 and later, MacBook Air M2 2022 and later).

---

## Real-Time Power Dashboard

The menu bar dropdown shows live power data pulled directly from the system firmware. Every metric listed below is individually toggleable in [Settings](Settings-Guide).

| Metric | Description |
|---|---|
| **Battery Percentage** | macOS-calibrated or raw hardware value |
| **Power Source** | What's currently powering the system |
| **Time Remaining** | Estimated time until full or empty |
| **Battery Mode** | Charging, plugged in (not charging), or discharging |
| **Battery / Adapter V, A, W** | Voltage, current, and wattage for each |
| **Temperature** | Current battery temperature in °C |
| **Cycle Count** | Number of full charge-discharge cycles |
| **Battery Health** | Current max capacity as % of original |
| **Uptime** | System uptime since last boot |

Power metrics (voltage, current, wattage) are polled at 1-second intervals only while the menu is open, so the app has near-zero resource usage when the menu is closed.

<!-- Screenshot: Menu bar dropdown with all metrics visible -->
![Power Dashboard](images/PowerDashboard.png)

---

## Power Flow Visualization

A Sankey diagram in the menu shows how power flows through your system in real time — from adapter and battery to system load. At a glance, you can see whether your MacBook is charging, discharging, or running on pass-through power, and how many watts are going where.

<!-- Screenshot: Sankey diagram showing adapter power splitting to battery charging and system -->
![Power Flow Diagram](images/PowerSankeyView.png)

### Reading the Diagram

- **Left side** shows the power sources (adapter, battery, or both)
- **Right side** shows the destinations (system load, battery charging)
- The width of each flow is proportional to the power (watts) flowing through it

### Common Scenarios

**Charging:** The adapter icon appears on the left. Power flows to both the battery (charging) and the system (running your MacBook).

**At charge limit:** The adapter icon on the left, the system on the right. All power goes to the system; the battery is idle.

**On battery:** The battery icon on the left, the system on the right. All power comes from the battery.

**Underpowered charger:** Both adapter and battery appear on the left. The charger can't supply enough power alone, so the battery supplements it.

---

## Hardware Battery Percentage

The battery percentage shown by macOS is not the raw value from the battery management system — it's calibrated, and typically differs by 2–7%. When Hardware Battery Percentage is enabled, Stasis uses the raw value from the firmware for all features, including the charge limit, sailing mode, and dashboard display.

### Which should I use?

Hardware Battery Percentage is more accurate and makes charge management more precise. The macOS percentage is what you see everywhere else in the system, so it may be more intuitive. Either works fine; it's a matter of preference.

### Example

Hardware Battery Percentage is off. Your charge limit is set to 80%, and macOS shows 80%. The hardware value is actually ~77%. If you enable Hardware Battery Percentage, the display drops to 77%, and Stasis charges a bit more to reach a true 80%.

---

## Menu Bar Icon

Stasis replaces the default macOS battery icon with its own, showing:

- A battery fill indicator proportional to your current charge
- An optional percentage readout next to the icon
- A charging bolt when charging, or a plug icon when plugged in but not charging
- A red fill when the battery drops below 10%

Both the percentage and the state icon are toggleable in [Settings](Settings-Guide).

<!-- Screenshot: Close-up of the menu bar icon in various states (charging, plugged in, discharging, low battery) -->
![Menu Bar Icon States](TODO)