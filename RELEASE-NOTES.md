# VRAM GPU Desk 2.0

## New in 2.0 — Turbo dashboard

**Turbo** pairs VRAM, GPU load and temperature gauges with mini-graphs. Each fan has its own icon and RPM reading.

**One or two NVIDIA GPUs.** Compare current readings with recent trends and adjust cooling in the same window. With two cards, each has its own gauges and settings. The computer’s RAM, CPU and optional power supply readings appear once.

**PSU connector current.** On supported power supplies such as the MSI MPG Ai1300TS, the panel shows the highest current on any pin when available, otherwise the connector total. At **12 A** an orange flame appears. Above **12 A** both the flame and the reading turn red. These visual cues leave hardware limits and protection settings unchanged.

_The screenshots use simulated readings._

![One NVIDIA GPU · Graphite](images/turbo-2.0-graphite.png)

[One NVIDIA GPU · System](images/turbo-2.0-system.png)

![Two NVIDIA GPUs · Graphite](images/turbo-2.0-dual.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)

# VRAM GPU Desk 1.29.1

## New in 1.29.1 — runtime values from real Windows process dates

**Fixed runtime values on real processes.** The runtime parser now accepts the Microsoft/.NET date format returned by the Windows helper, as well as ISO timestamps. Previously, a valid Windows creation time could appear as **—** in the runtime column.

Counting rules are unchanged: processes already running at VRAM startup are counted from that startup; later processes from their creation time. Values remain in hours and minutes, with numeric sorting and stable refreshes. The native process-identity format and process actions are preserved.

Synthetic demonstration of the corrected runtime column, with PSU power and connector currents enabled.

**Compare instances of the same application.** For instances started during the current VRAM session, a longer runtime helps identify the one started earlier. If both were already running before VRAM started, their displayed times are the same and cannot reveal their actual startup order.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.29.1-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.29.1-Installer.zip)

# VRAM GPU Desk 1.29

## New in 1.29 — application runtime in the GPU process list

**Hours and minutes beside each process.** A separate runtime column shows how long each listed application or service-host process has been running during this VRAM session. Processes already running when VRAM starts are counted from VRAM startup; later processes are counted from their own creation time.

**Stable process identity and numeric sorting.** Refreshing, filtering or sorting does not restart the counter. Reused PIDs are distinguished by process identity, and rows for the same process on multiple GPUs share the same elapsed time. The count resets when VRAM restarts; an unavailable or invalid creation time is shown as **—**.

For services, the value belongs to the containing process; it is not an independent timer for a service restarted inside a shared host. The unified controller from 1.28, multi-row forced release and configurable quick buttons are retained. Forced closure can lose unsaved work.

Synthetic demonstration: the runtime column and enabled PSU card with power and both connector-current readings.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Installer.zip)

# VRAM GPU Desk 1.28

## New in 1.28 — one controller and fewer processes

**One shared control process.** `VRAM-Desk-Control.exe` now handles GPU temperature, fans, PSU telemetry and local license state. The four separate client helpers have moved into the existing Probe through independent channels. The interface also starts in one JVM process, using `win.norestart=true`.

**15 → 4 processes verified on the installed single-GPU system with the modules enabled.** The four processes are the interface, Probe, Control and ControlTask. This means one shared controller, rather than one process for the entire application. Four Windows tasks are migrated to one Control task; path, identity, hash and access-control checks and control recovery are retained.

**Checked startup and lifecycle.** Installation, active control telemetry and the four-process layout were verified on this computer. Concurrent connections, communication loss and two GPU sessions were tested with models and isolated pipes; a second physical GPU was not validated. Second-GPU control remains experimental. The process-list actions and configurable quick buttons from 1.27 remain available.

Current interface in Graphite and System themes, using synthetic demonstration readings. The Windows process count above was verified separately on the installed application.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Installer.zip)

# VRAM GPU Desk 1.27

## New in 1.27 — release selected processes from the context menu

Select one or several rows with **Ctrl / Shift**, then right-click and choose **Force-unload selected from memory**. The batch starts immediately, without a confirmation dialog. **Forced closure can lose unsaved work.**

Applications are force-terminated by their exact process identity. Supported dedicated services are stopped through Windows service control, and completion requires the original process to exit. Protected system processes and shared service hosts are excluded. Rows belonging to the same process on multiple GPUs are handled once; changed or missing identities are skipped. Windows and the driver may release VRAM after process exit.

The four old action buttons below the table have been removed; configurable one-click quick buttons remain. A batch summary and per-row results are available from the context menu.

Synthetic demonstration: multi-selection and the context-menu action in Graphite and System themes.

![Graphite — 1.27](images/process-release-1.27-graphite.png)

[System — 1.27](images/process-release-1.27-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Installer.zip)

# VRAM GPU Desk 1.26

## New in 1.26 — workload power ceiling and steadier temperature control

**A workload power ceiling independent of the temperature target.** Set a watt limit before the next GPU-control connection. **0 = Auto** selects 80% of the power limit captured at connection, respects the GPU’s reported hardware range and preserves an already lower limit. Auto is based on the captured current limit, not a hard-coded RTX 5090 profile.

**Faster native temperature feedback.** The controller evaluates temperature every **500 ms**, reduces power more quickly and applies clock restrictions earlier when supported, then recovers more slowly. A stale UI reading alone no longer recreates the regulator. RPC waits are bounded to 3 seconds, the UI heartbeat runs every 4 seconds and the native heartbeat expires after 20 seconds; on expiry, the existing caps are retained. This is not a guarantee of indefinite control, recovery from a hung driver or protection against PSU transients. Second-GPU control remains experimental.

**Mute the current MSI MPG Ai1300TS alarm once.** An explicit checkbox sends a one-shot command through MSI’s existing **MSIPSU MUTE** function and then resets. It requires the installed MSI Center DLL accepted by the application’s hash checks. It is not a permanent mute switch; unmute is not verified, and an uncertain result is not retried automatically. Existing device protections remain unchanged. Actual buzzer silencing has not been physically verified.

**Validation boundaries.** In a simulated step response, the model reached a 400 W minimum at 10 seconds instead of 40 seconds; this is a model example, not a measurement from a GPU under load. On the installed 1.26 build at idle, readback confirmed a 460 W ceiling from a captured 575 W limit while preserving the saved 73 °C target. This confirms configuration and readback, not cooling effectiveness under hardware load. The interface images below use synthetic demonstration values.

Windows x64 EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · Installer ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

![Graphite controls](images/control-1.26-graphite.png)

[System controls](images/control-1.26-system.png)

# VRAM GPU Desk 1.25

## New in 1.25 — CPU and RAM in the transparent overlay

**Five gauges in one compact overlay.** CPU utilization and physical system RAM usage are shown in percent after the three GPU gauges, separated by a small gap. **COMP** is centered above CPU and RAM. CPU uses a teal fill; RAM uses lime green. The existing GPU gauge size and fonts are retained.

**The same validated readings as the dashboard.** The added gauges reuse the existing CPU/RAM telemetry; they do not add another hardware polling process. Missing, invalid or stale readings display **—**, rather than a false zero.

**One shared computer group for two GPUs.** With two NVIDIA cards, COMP appears once beside the first GPU overlay. The second card keeps its own three-gauge overlay and independent position. Second-GPU control remains experimental.

Transparent backgrounds, automatic light/dark text contrast, display-height scaling, saved positions, dragging and double-click to open the application are retained. The examples below use synthetic demonstration values.


| Overlay on a dark background | Overlay on a light background |
| --- | --- |
| ![Overlay on a dark background](images/overlay-cpu-ram-dark.png) | ![Overlay on a light background](images/overlay-cpu-ram-light.png) |

[Two GPU overlays with one shared COMP group](images/overlay-two-gpus-1.25.png)

# VRAM GPU Desk 1.24

## New in 1.24 — GPU control startup

Fixed a protected-data path and permissions issue that could prevent native GPU control from starting when launched through Windows Task Scheduler with a minimal environment. Ownership, access-control and recovery checks remain enabled.


# VRAM GPU Desk 1.23

## New in 1.23 — compact numeric controls and consistent theme contrast

**Seven numeric fields use horizontal −/+ controls.** Temperature target, overheat-warning threshold, idle-cooling target, minimum fan percentage, emergency GPU-load percentage, refresh interval and overlay scale share compact controls with inline units and a thin color accent. Keyboard entry and dynamic model limits, including reported hardware bounds, are retained.

**Matching inputs in both themes.** The language, theme and GPU selectors, search field and quick-button editor follow the same accent style. The System theme uses white input backgrounds with dark text; Graphite uses dark input backgrounds with light text. Focused, selected and disabled states and dropdown popups follow the active theme.

**Higher configured thresholds stand out.** The soft temperature target uses red text when set **above 80 °C (81 °C and higher)**; the overheat-warning threshold uses red text from **86 °C**. These colors describe the **configured threshold**, not the current GPU temperature or a live temperature alarm. Control algorithms, the 78/85 °C default target/warning values and saved preferences are unchanged. Persistent recovery, the application log and maximum-pin/total PSU-current labels from 1.22 are retained.

[System theme — light fields](images/temperature-fields-light.png) · [Graphite theme — dark fields](images/temperature-fields-dark.png)

Windows x64 EXE — `VRAM-GPU-Desk-1.23-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.23-Installer.zip`

# VRAM GPU Desk 1.22

## New in 1.22 — persistent recovery, application log and clearer PSU current

**Persistent control recovery.** While Force control recovery is enabled, checked retries continue without a retry-count limit: after 5, 10, 30, then every 60 seconds. The latest ON/OFF choice is retained through controller stop and restart. A nonmodal loss warning closes automatically only after fresh telemetry confirms recovery. Native ownership, teardown and hardware-limit checks remain in force; this does not provide exclusive control over MSI Afterburner or another controller.

**Application log.** A separate button opens a log of per-GPU control loss, recovery and retry events, plus initial states and changes of all control-related checkboxes. Each record includes UTC and local timestamps. Temperature logging starts at **78 °C**, records subsequent whole-degree changes, and marks the return below 78 °C. The viewer shows up to 500 events from the current session. UTF-8 files persist locally at `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`, rotating at 2 MiB with five archives.

**Maximum pin current or connector total.** For each of up to two physical PSU GPU-power ports, the card shows the maximum of the available individual pin-current readings if at least one is known, including incomplete pin data. If no individual readings are available, it shows the measured connector total instead. Labels explicitly distinguish **max** and **total**. Unknown sensors remain —; a measured zero stays zero. Tooltips retain individual pin readings and the total when available. A rail current is not substituted for a connector measurement.

**Updating from an old 1.9 installation.** An older copy under LocalAppData can remain running even when 1.22 has installed correctly in Program Files, making the old interface appear to lack newer settings. Before setup, exit the old copy through its tray menu; after setup, use the current Start menu shortcut and check **v1.22**. If a shortcut still points to the old folder, use the installed Program Files copy and correct that shortcut. An old running window does not mean the new controls were removed.

Windows x64 EXE — `VRAM-GPU-Desk-1.22-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.22-Installer.zip`

# VRAM GPU Desk 1.21

## New in 1.21 — optional PSU telemetry and automatic overlay contrast

**Optional layout.** When PSU monitoring is OFF or no compatible PSU is detected, the PSU card is hidden and the other cards use the available width, without an empty placeholder. Once a PSU has been detected, temporarily unavailable readings keep its card visible with dashes.

**More compact dashboard.** The “Time with VRAM > 50%” card has been removed from both single- and dual-GPU layouts. The 30-day application ranking and stored history are retained.

**Optional PSU monitoring is OFF by default.** Enable it with the separate settings checkbox to add a PSU card beside the existing indicators. It shows available output power and up to two actual GPU power-connector current groups. Missing or stale measurements display —; rail currents are not presented as individual GPU connector readings. Read-only PSU queries use a separate protected component installed with the application's one-time UAC setup; they do not acquire GPU control.

**Compatibility is model-specific.** Read-only telemetry was verified on an MSI MPG Ai1300TS. Ai1600TS is protocol-qualified. Selected Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS and additional NZXT E-series readers passed synthetic protocol checks; their physical hardware validation is pending. Corsair provides measured output watts; Thermaltake's rail-derived total is explicitly marked calculated; NZXT provides rail data without inventing a total. be quiet! Dark Power Pro 14 IO is researched; Seasonic OptiGuard and ASUS products have no qualified reader in this release. This is not universal support for six brands. See [PSU compatibility](docs/psu-compatibility.md).

**Automatic overlay text contrast is ON by default.** Text adapts to the background; turn the option off to retain manual light/dark text selection. Transparent backgrounds, compact gauges, separate overlays for two NVIDIA GPUs, double-click to open the main window, saved positions and temperature colors/alarms are retained.

The graphite screenshots below use synthetic demonstration readings, including PSU values. GPU settings, process actions, emergency modes and existing saved choices retain their behavior.

Windows x64 EXE — `VRAM-GPU-Desk-1.21-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.21-Installer.zip`

# VRAM GPU Desk 1.20.1

Double-click either GPU overlay with the left mouse button to open the main application, including from the tray or minimized state. Works with locked and unlocked overlays; dragging does not trigger opening. Existing settings, controls and quick buttons are preserved. The overlay settings dialog includes localized guidance in all12languages.

# VRAM GPU Desk 1.20

- Compact transparent GPU overlay: three filling gauges for VRAM occupancy, GPU load and temperature. No background panel; above ordinary Windows windows without taking keyboard focus.
- Default size: ≈164 × 114 physical pixels per NVIDIA card, independent of Windows DPI scaling. 75–200% size adjustment; bold outlined numbers; position lock and light/dark text.
- Two NVIDIA GPUs have separate movable overlays with independently saved positions.
- Temperature colors: ≤40 °C green;41–75 yellow;76–81 orange;82–86 red;≥87 bright red with blinking fill. Numbers remain visible.
- At ≥88 °C a short beep repeats every3seconds. Sound defaults ON, can be disabled separately, and remains independent of overlay visibility. Stale/missing telemetry cancels sound.
- Floating display defaults OFF. Settings available from the dashboard and tray; positions and choices persist.
- Existing NVIDIA control, process actions and both emergency modes retain their behavior. Second GPU control remains experimental. GPU controllers such as MSI Afterburner may conflict when modifying the same settings.
- Windows x64;12 languages; English is the main description. Installation of the control component requires one UAC confirmation.

The overlay uses existing telemetry; it performs no additional GPU control. Protected UAC/lock-screen and exclusive-fullscreen display are not guaranteed. The private CUDA-quota prototype is separate and is not included in1.20.
