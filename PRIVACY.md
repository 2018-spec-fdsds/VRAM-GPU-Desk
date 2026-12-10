# Local data and privacy

This document describes VRAM GPU Desk 1.24. English is the primary language.

## Local application data

The application retains preferences, per-GPU settings, quick-button bindings, recorded usage history and local application logs. CSV exports and other user-selected text files are written to the locations you choose. Logs use UTF-8 and include timestamps and GPU-control events.

Windows device information can be read locally and used to derive a stable device identifier. Such an identifier is device-derived, not anonymous. Protected local application state uses Windows security mechanisms and restricted access; these are not a guarantee against changes by a local administrator.

## Network and user content

The application does not include a designed-in telemetry uploader, cloud inference service, automatic updater or runtime model downloader. This describes the application; it is not a guarantee of OS-wide network isolation or of third-party Windows/driver behavior.

Local monitoring does not require reading prompts, model inputs, images, videos or application document contents. Device information, settings and logs are not designed to be automatically uploaded by the application.

Use is subject to [PolyForm Noncommercial 1.0.0](LICENSE.md). Commercial use requires separate permission.


## Explicit MSI buzzer command in1.26

PSU sensor polling remains read-only. The optional, user-triggered MSI MPG Ai1300TS buzzer command is a local hardware write through the installed, hash-verified MSI Center module. It suppresses the current signal once, checks that the protection configuration remains unchanged, and does not upload data or automatically retry an uncertain result.
