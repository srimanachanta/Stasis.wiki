Stasis uses a three-process architecture to separate what needs elevated privileges from what doesn't.

| Component | Privilege | Role |
|---|---|---|
| **Stasis** | User | UI, business logic, menu bar |
| **helper** | User | Reads battery/adapter voltage, current, and power from the SMC |
| **charging-helper** | Root | Writes to the SMC (charge inhibit, force discharge, MagSafe LED) |

## Reading Metrics

Battery and adapter data (voltage, current, wattage) come from the System Management Controller (SMC) — a chip on the logic board that manages power, fans, and sensors. Stasis reads these values through an unprivileged XPC service embedded in the app bundle. Power metrics are polled at 1-second intervals only while the menu is open.

For most other data — battery percentage, health, cycle count, temperature, charging state — Stasis uses Apple's IOKit framework, the same one macOS itself uses for the native battery icon. Stasis registers for IOKit notifications so it reacts instantly to events like plugging in the adapter or the battery percentage changing, rather than polling. This means near-zero CPU and energy usage when the menu is closed.

## Writing SMC Keys (Charge Management)

Controlling charging behavior requires writing to SMC keys, which needs root privileges. Stasis handles this through a separate LaunchDaemon (`charging-helper`) that runs only when "Manage Charging" is enabled in settings. The daemon is registered via `SMAppService`, which is why macOS asks you to approve it in System Settings → Login Items.

The daemon only runs while charge management is active. When the XPC connection to Stasis is lost (app quits, crashes, or charging management is turned off), the daemon automatically resets all SMC keys to their defaults and exits. This means if Stasis ever stops unexpectedly, your MacBook reverts to normal charging behavior.

## Why SMC Instead of IOKit?

The SMC is powered even during deep sleep, so charge inhibit and force discharge settings persist through sleep and lid-close. IOKit power assertions can keep the system awake, but they can't control hardware-level charging behavior.
