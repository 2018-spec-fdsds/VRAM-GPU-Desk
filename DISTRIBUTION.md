# Distribution

Current version: **2.0**, Windows x64.

- [EXE installer](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe)
- [Installer ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)
- [SHA-256 index](SHA256SUMS.txt)
- [Release notes](RELEASE-NOTES.md)

The ZIP contains the same EXE installer, checksum, instructions and license. Java is included. Run the installer and approve the Windows prompt to register the protected control component.

## Turbo dashboard in 2.0

**Turbo** pairs VRAM, GPU load and temperature gauges with mini-graphs. Each fan has its own icon and RPM reading.

**One or two NVIDIA GPUs.** Compare current readings with recent trends and adjust cooling in the same window. With two cards, each has its own gauges and settings. The computer’s RAM, CPU and optional power supply readings appear once.

**PSU connector current.** On supported power supplies such as the MSI MPG Ai1300TS, the panel shows the highest current on any pin when available, otherwise the connector total. At **12 A** an orange flame appears. Above **12 A** both the flame and the reading turn red. These visual cues leave hardware limits and protection settings unchanged.

## Windows runtime-date fix in 1.29.1

The native Windows collector emits Microsoft JSON dates. The runtime parser now accepts this actual wire format as well as ISO, fixing dashes for processes with a verified creation time. The raw identity string used by process actions is unchanged.

Timing helps compare instances of the same application during the current VRAM session. Longer duration indicates an earlier start within that session. If both instances predate VRAM, both counters start with VRAM and cannot reveal the original launch order.

Validation includes the real .NET serializer through production JSON parsing, the table and UTF-8 CSV, plus read-only checks against live Windows process telemetry using the installed build.

## Process runtime in 1.29

The process table now has a separate runtime column in hours and minutes, sorted numerically. A process already running when VRAM starts is counted from VRAM startup. A process created later is counted from its own creation time. Refresh, sorting and filtering do not reset the count; reopening VRAM starts a new counting session. Unknown or invalid creation times display **—**. A service row uses the containing process lifetime, not a separately measured service-restart timestamp.

The unified controller, four-process architecture, independent control recovery, optional PSU power and connector-current readings, configurable quick buttons and batch context-menu release are retained. Forced closure can lose unsaved work.

## Unified control in 1.28

One `VRAM-Desk-Control.exe` serves temperature, fans, PSU telemetry and local protected state. Four former per-module client processes move into the existing Probe through separate channels, independent of telemetry sampling. The Java launcher now starts one JVM without a second packaging process.

On the verified one-NVIDIA-GPU installation with all modules enabled, Windows showed **4 processes instead of 15**: the interface, Probe, Control and ControlTask. This is a single control process; it does not mean the entire application runs in one process. The installer migrates four checked Windows tasks to one Control task and retains identity, ACL, payload-hash and recovery checks. A failure of the shared host can affect all its modules; their channels keep independent deadlines and recovery.

Installed startup and active control were verified, with 158 installed file hashes matching the release payload. Concurrency, communication loss and two GPU sessions were exercised with isolated pipes and fake drivers; a heavy GPU-load test was not performed. Second-GPU control remains experimental.

## Process actions in 1.27

Select one or several rows with Ctrl/Shift, then right-click **Force-unload selected from memory**. The action starts without confirmation and may lose unsaved work. Exact process identity is checked again against one fresh snapshot; repeated rows for the same process on multiple GPUs are handled once. Supported dedicated services use Windows Service Control Manager; protected processes, shared service hosts and changed identities are skipped. Success requires the original process to exit and, for services, SCM Stopped. Driver-managed VRAM release may take additional time.

The four previous action buttons below the table are removed; configurable quick buttons remain. Results remain visible below the table, with per-row details available in the context menu. Descriptions are available in 12 languages, English first. Dashboard examples use synthetic data.

## Control and MSI buzzer in 1.26

The GPU workload ceiling is applied before temperature feedback:0 chooses80% of the captured current limit, clamped to hardware bounds and an existing lower cap; explicit values use watts. Native500ms feedback reduces power and supported graphics clocks during heating. UI telemetry age alone does not recreate the controller; bounded request failures initiate recovery with limiting settings retained. After the20s native heartbeat expires, limits are retained rather than continuously regulated. Unresponsive drivers and electrical PSU transients remain outside any software guarantee.

MSI MPG Ai1300TS offers an explicit one-shot command to suppress the current buzzer. It reuses MSI PSU MUTE through the installed hash-verified MSI Center module. The checkbox clears after an attempt; no permanent mute/unmute or uncertain-outcome retry is claimed. PSU protection configuration is checked before/after.

The sudden-load and communication-loss tests used models/fake drivers. Live installation/readback confirmed460W from575W with the saved73C target; a live heavy-load thermal test and a hardware buzzer command were not performed. New pictures use synthetic values.

## Overlay in 1.25

CPU and physical RAM usage join VRAM, GPU utilization and GPU temperature in the transparent overlay. COMP is centered over the teal CPU and lime RAM gauges. Computer metrics appear once with two NVIDIA GPU overlays.

## GPU control startup in 1.24

Fixed a protected-data path and permissions issue that could prevent native GPU control from starting when launched through Windows Task Scheduler with a minimal environment. Ownership, access-control and recovery checks remain enabled.

Older installer binaries have been removed from the published reachable history. The descriptive release history is retained; archived releases are not offered as downloads. Previously downloaded copies and old GitHub caches are outside this removal's control.

See [Local data and privacy](PRIVACY.md).

## Input design in 1.23

All seven numeric editors use horizontal minus/plus buttons, inline units and thin color accents. Language/theme/GPU selectors, search and quick-button editing use matching text fields. Theme inversion applies throughout: System has white fields and dark text; Graphite has dark fields and light text. Popup, focus, selection and disabled states follow the selected theme.

Configured target-temperature digits become red above 80 °C (from 81 °C); configured overheat-warning digits become red at 86 °C or higher. This marks the configured values, not the current GPU temperature alarm. Keyboard entry, dynamic hardware bounds, saved values, defaults of 78/85 °C and control algorithms are retained.

## New in 1.22

- Persistent checked control recovery at 5/10/30/60-second intervals while enabled, without a retry-count cutoff. Loss warnings close after fresh confirmation of recovery.
- Application log with UTC/local timestamps, per-GPU control events, checkbox states and temperature changes from 78 °C; local UTF-8 files with rotation.
- Each PSU connector shows maximum available individual pin current, otherwise measured connector total, with explicit max/total labels. At least one valid pin sensor is sufficient; missing readings remain unknown.

### Upgrading from a running 1.9 copy

Exit the old copy using its tray **Exit** command before running setup. A legacy instance under LocalAppData can remain active even after 1.24 is installed correctly in Program Files, displaying the older interface and fewer controls. After installation use the current Start menu shortcut and check **v1.24**. Correct any shortcut that still targets the old LocalAppData folder. Setup's normal shutdown prompt covers the verified target installation, so an older copy in another folder should be exited separately.

## Compact dashboard

**More compact dashboard.** The “Time with VRAM > 50%” card has been removed from both single- and dual-GPU layouts. The 30-day application ranking and stored history are retained.

## Optional PSU monitoring

**Optional layout.** When PSU monitoring is OFF or no compatible PSU is detected, the PSU card is hidden and the other cards use the available width, without an empty placeholder. Once a PSU has been detected, temporarily unavailable readings keep its card visible with dashes.

PSU monitoring is OFF by default. Enable the separate setting to show the PSU card. Its protected read-only host is installed with the same one-time UAC setup and uses no GPU control lease. Compatibility is qualified per model; see [PSU compatibility](docs/psu-compatibility.md). Automatic overlay text contrast is ON by default, with manual light/dark text available when disabled.

## Installation and launch

Run setup normally from the signed-in administrator account and approve its one-time UAC prompt. The Program Files location is fixed and protected. Entering another administrator's credentials is not supported.

If a verified target copy is running, setup asks whether to close it normally. With consent, Windows Restart Manager requests normal JVM shutdown, and setup waits for the application, launcher and controller files to be released. No forced process termination is used. Refusal, cancellation, veto, timeout or remaining file locks prevents replacement; manual tray Exit and retry remain available.

The final **Launch VRAM GPU Desk** checkbox is checked by default and can be cleared. A fixed native gate verifies normal rights and the same interactive user before starting the app. If the required normal context is unavailable, launch it with the normal Start menu shortcut. Silent setup neither closes a running application automatically nor launches the app afterward. This checkbox preserves the separate saved Windows startup choice.

GPU temperature control requires one UAC confirmation when installing the control component. Subsequent enabling of temperature control and cooling uses that installed channel without further UAC prompts. Monitoring itself does not require UAC.

## NVIDIA panels and recovery

NVIDIA GPUs only; AMD and Intel controls are unsupported. Model/driver capabilities still determine available controls. Two supported NVIDIA GPUs use independent panels and settings; control of the second NVIDIA GPU is experimental. One NVIDIA plus AMD/Intel uses one NVIDIA panel. The process/history GPU filter does not retarget either controller.

Control loss shows a warning and manual Retry. Force control recovery defaults ON for new or missing settings; explicitly saved OFF is preserved. Recovery is saved per GPU and uses 5/10/30/60-second backoff after confirmed teardown and fresh same-GPU data. It retains native safety checks and cannot provide exclusive control against MSI Afterburner. Both emergency options remain OFF at each launch. See the feature descriptions in the [English README](README.md).

One-GPU minimum is 1200×900; the current two-GPU workspace requires 1920×1050.

## Per-device NVIDIA capabilities

Version 1.20 adapts power and optional clock control to the actual device rather than a fixed model wattage. Every session captures its starting power limit as the session ceiling and restoration baseline, not the factory default. Acquiring the session performs no initial power or clock write. Power changes scale at 1% of the starting session limit per second, bounded by the GPU’s reported range and session ceiling; clocks use a validated supported range.

Supported power-only regulation remains available when clock control is unsupported. A valid temperature can still drive power-only regulation if GPU utilization is unknown. Targets above reported hardware temperature limits are blocked; missing limits remain unknown. Unsupported features stay visible as unavailable. Fan recovery is independent of power-client recovery. Available operations depend on BIOS, OEM, driver and laptop restrictions, separately for each GPU.

The [NVIDIA RTX 30-and-newer reference](docs/nvidia-rtx30-plus/README.md) and [UTF-8 CSV](docs/nvidia-rtx30-plus/REFERENCE-GPUS.csv) contain 45 documentary model/variant groups: 27 desktop and 18 laptop. They are not 45 hardware tests or executable TGP presets. The RTX 3060 Ti 200 W row describes the reference specification, not all GDDR6X or OEM variants.

## Shared RAM and CPU dashboard

System RAM shows physical memory used/total in GiB, usage percentage, available memory and a five-minute graph. Its total is physical RAM usable by Windows, separate from VRAM and page-file commit.

The CPU card shows overall utilization, physical-core and logical-thread counts, and an instantaneous utilization bar for each physical core. Core bars group their logical threads; overall load is weighted by logical processors. Built-in Windows measurements need no extra UAC prompt, driver or external monitoring application. Missing, invalid or more than six-second-old readings are unavailable: RAM shows a gap in its history graph; CPU shows **—** and unavailable core bars.

With one GPU, VRAM usage, GPU load, GPU temperature, system RAM and CPU remain visible together; optional PSU monitoring adds its own card. With two supported NVIDIA GPUs, each GPU has its own three indicators and complete controls. Thin vertical dividers separate the GPU areas and the shared RAM/CPU/optional-PSU area. Shared system indicators appear only once, independently of GPU selection. All three fan indicators stay visible by wrapping when needed; fan-control logic is unchanged.

## Window behavior

The saved **Minimize to tray** checkbox is enabled by default. Turn it off to minimize the window to the Windows taskbar. This does not change the separate Windows startup choice or the close-button behavior.

## Package integrity

Compare the downloaded file's SHA-256 with [SHA256SUMS.txt](SHA256SUMS.txt) or its adjacent .sha256 file. The installer does not carry a personal publisher certificate.

## License and contents

The repository distributes the current compiled application binaries, documentation and synthetic demonstration screenshots. Application sources are not published. Use is governed by [PolyForm Noncommercial 1.0.0](LICENSE.md); commercial use requires separate permission. Preserve the terms and notices. Third-party components retain their own runtime license notices.
