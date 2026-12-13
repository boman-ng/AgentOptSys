# Windows Laptop — Power, EC Control, Display & OEM Driver Delta

> **Scope**: Portable form-factor delta layered atop `windows-common`.

## 1. Modern Standby (S0ix), Power Overlays & Battery Throttling
- **Attention Signals**: Unexplained CPU clock ceilings on AC or battery, elevated wireless latency jitter on battery, or a base power scheme misaligned to a power-saver overlay state.
- **Stop Boundary**: Stop when AC/DC clock scaling, thermal headroom, wireless battery jitter, and full S0ix hibernation protection all operate cleanly.
- **Inspection Dimensions**:
  1. Active base power scheme **and** effective OS power-mode overlay across both AC and DC states (measuring only on battery can mask hidden AC frequency-cap inheritance).
  2. Battery wireless power-saving aggressiveness and processor min/max scaling floors.
  3. Standby architecture (Modern Standby S0ix vs. legacy S3) and full hibernation availability.
- **Trade-offs & Direction**:
  - **Align Base Scheme & Respect OS-Protected Overlays**: Restore hijacked base schemes to balanced defaults and normalize overly high AC idle processor floors; guide users to toggle OS-protected battery power modes via Settings UI rather than forcing protected registry writes.
  - **Balance Battery Latency vs. Endurance**: Step down overly aggressive DC wireless power saving one tier only when battery latency spikes are measured.
- **Verification Dimensions**: Normal AC/DC boost scaling under light load, stable battery wireless jitter, and verified full hibernation support for S0ix safety.

## 2. Firmware/EC Battery Charge Limiting (Zero-Resident Continuity)
- **Attention Signals**: Desk-bound plugged-in usage where battery longevity matters, or loss of OEM battery protection after removing a heavy vendor management suite.
- **Stop Boundary**: Stop if the user requires full mobile capacity daily, or if UEFI/BIOS natively enforces charge thresholds that persist across cold shutdown without OS help.
- **Inspection Dimensions**:
  1. Native UEFI/BIOS charge-threshold controls first.
  2. Documented firmware ACPI/WMI interfaces and live battery telemetry (charge/discharge power draw, pack voltage, design vs. full-charge capacity).
- **Trade-offs & Direction**:
  - **Hardware Hysteresis & Power Bypass**: Prefer firmware EC-managed dual thresholds so hardware enforces true AC power bypass (`0` net charge/discharge at upper bound) with zero background CPU load.
  - **Hardened Cold-Boot Restoration**: If firmware drops thresholds after full power-off, apply the `_common` least-privilege persistence model (locked privileged directory/store, concurrency mutex, strict range allow-list, idempotent read-before-write on low-frequency boot/resume events) and remind users to perform periodic full cycles for fuel-gauge calibration.
- **Verification Dimensions**: Live telemetry confirms charging halts cleanly at upper threshold with power bypass; simulated drift and reboot restore limits idempotently; verify retention across full S5 cold shutdown; non-privileged tampering blocked.

## 3. Display Comfort & Color Pipeline (Conditional Diagnostic Branch)
> **Trigger**: Engage only when the user reports harsh glare/cool shift after OEM debloat, washed-out contrast on battery, or multi-monitor color bleed. Leave well-calibrated displays untouched.
- **Attention Signals**: Sudden harsh cool white point after removing a vendor 3D-LUT service, battery contrast shifting, or stacked blue-light filters fighting over display gamma.
- **Stop Boundary**: Stop if the display is comfortable and neutral; for strict professional color accuracy, require hardware colorimeter profiling rather than manual tuning.
- **Inspection Dimensions**:
  1. **Output Ownership**: Confirm which GPU directly drives the built-in panel (integrated GPU on most hybrid laptops; discrete GPU color panels do not govern the internal screen).
  2. **Panel & Pipeline Stack**: Panel dimming type (DC flicker-free vs. low-frequency PWM) before lowering brightness, native panel white-point/gamma baseline, driver dynamic-contrast/backlight interference, active per-monitor color profiles (checking for corrupt empty spool files), OS calibration loader state, and competing night-light filters.
- **Trade-offs & Direction — Four-Layer Hierarchy**:
  1. **Physical Backlight**: On DC-dimmed panels, reduce excessive indoor brightness first to eliminate raw glare.
  2. **Strip Driver Interference**: Disable battery dynamic-contrast/gamma-crushing features and remove corrupt empty color-spool files.
  3. **Single Color Authority**: Reset all unused layers to neutral and pick one master: either a per-monitor-bound native OS color calibration profile (zero resident apps, external displays isolated, paired with an on-demand neutral reset toggle for color-critical work) or a single lightweight circadian scheduler over a neutral base. Prefer documented OS color APIs over undocumented vendor DLL calls.
  4. **Readability Aids**: Offer optional interactive font-smoothing tuning and dark-mode scheduling without forcing overrides.
- **Verification Dimensions**: Hardware LUT/pipeline state readback matches target, simulated reset + native calibration reload proves reboot persistence, external monitors remain isolated, and human visual confirmation passes.

## 4. Hybrid-GPU & Wireless OEM Driver Boundaries
- **Attention Signals**: Planning display, chipset, or wireless/Bluetooth combo driver updates on an OEM portable system.
- **Stop Boundary**: Do not replace a healthy OEM-tuned integrated GPU driver with a generic reference package unless resolving a verified defect.
- **Inspection Dimensions**:
  1. OEM vs. generic provenance across integrated GPU, discrete GPU, platform chipset/PEP, and wireless/Bluetooth combo adapters.
  2. Companion virtual-bus or multi-screen software dependencies tied to the current wireless driver architecture.
- **Trade-offs & Direction**:
  - **Isolate Fragile OEM Bindings**: Update platform chipset/power drivers independently of OEM iGPU drivers; keep wireless upgrades within verified compatible driver models and observe stability across sleep/wake cycles before updating companion Bluetooth drivers.
- **Verification Dimensions**: Smooth brightness control, functional hybrid-GPU offload, clean S0ix sleep/wake cycles with zero crashes, and stable wireless performance.
