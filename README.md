# Brickläsaren

A Tobtech desktop utility for reading access-tag numbers with an OMNIKEY 5427 CK. Windows uses PowerShell 5.1 and Windows Forms, without an application EXE. macOS uses a native Apple Silicon app (macOS 13 or later), supplied as an app and DMG.

The interface is Swedish. Supported output formats are **RCO – MIFARE + EM (mR + eR)**, RCO short/long ID, Axema VAKA and Bewator 2010/Omnis. Manufacturer and product names identify compatibility only; this project is not affiliated with those manufacturers.

## License

**Source available, not open source.** Private personal noncommercial use of official releases is free. Commercial, professional and organizational use requires a separate paid written license from Tobtech. Redistribution, rebranding and reuse in other products are restricted. Inspection, issues and proposed fixes are welcome under [LICENSE.txt](LICENSE.txt) and [CONTRIBUTING.md](CONTRIBUTING.md). No purchase or price is implied by downloading a release.

## Release status

[Official downloads](https://github.com/tstenkula/bricklasare/releases) are public and require no GitHub account. **Stable releases are listed on the downloads page.** Automated tests cover both platforms, and the published 3.5.2 → 3.6.0 and 3.6.0 → 3.6.1 installers have passed isolated installation tests. **Physical OMNIKEY acceptance testing is still pending**, including first-use setup, actual tag numbers and recovery. See [the hardware checklist](IT/Verifiering.txt).

## Start

- Windows: extract the complete ZIP and open `Starta-Bricklasaren.cmd`. Choose the access system on first use. If needed, the connection guide opens the [official EEM driver page](https://www.hidglobal.com/drivers/34881). Driver binaries are not bundled.
- Mac: open the DMG and drag `Bricklasaren.app` to a writable Applications folder. The app uses native smart-card support; no Windows driver is needed. See [Mac/README.md](Mac/README.md).
- Use one reader and one tag at a time. Follow the place/remove prompts. Verify an initial result against your intended access system.

Standard formats work without a reference tag. A previously verified local override is retained and must match the exact reader and firmware. See [first-start guidance](IT/Forsta-start.md) for the distinction between a tag's radio standard and the number format chosen by an access system.

## Features

- Persistent access-system selection and optional local color/logo settings. The default is **Marinblå**, `#003B55`, with no organization branding.
- Optional automatic clipboard copy after a completed scan and verified reader restoration; optional place/remove/completion sounds. No tag register or scan history.
- Ctrl+R / ⌘R reads, Escape cancels, Ctrl/⌘+1/2 copies the first/second output and Ctrl/⌘+3 copies both outputs in MIFARE + EM mode.
- **Rensa** clears the visible result without starting another read. It only clears the clipboard if it still contains the app's own last copied text.
- Guided connection diagnostics and a report that excludes tag numbers, private profiles and secrets.
- USB changes and wake events invalidate old results and schedule a fresh connection check after ongoing recovery has finished.
- Signed update feeds with stable and preview channels. When a new version is found, **Uppdatera** appears in the main window; one click starts installation and shows progress. See [Updates/README.md](Updates/README.md).

Local settings, recovery journals, reader profiles, logos and logs stay outside the source and release packages. The Windows data path remains `%LOCALAPPDATA%\Tobtech\Omnikey-RCO-v2` for compatibility; Mac uses `~/Library/Application Support/Tobtech/Bricklasaren`.

## Build and verification

Windows offline checks: `IT\Kor-sjalvtester.cmd`. Build a ZIP: `tools\build-windows.ps1`.
Mac: `Mac/build.sh`, followed by `dist/Bricklasaren.app/Contents/MacOS/Bricklasaren --full-self-test`. `--render-tests <folder>` renders the UI with synthetic data.

CI compiles both platforms, runs offline reader simulations, update verification and settings/resource tests, and builds packages. Hardware behavior and a full-day USB/memory soak still require a real reader. macOS builds are ad-hoc signed for Apple Silicon; they are not Developer ID signed or notarized. Windows publisher warnings are not removed by this release. Update-feed signatures authenticate downloads separately from operating-system code signing.

Version 3.5.2 also verifies signed update metadata at installation, binds Windows reader traffic to the identified USB network adapter, and checks malformed native responses with memory sanitizers. Free local/CI secret scanning, release controls and remaining trust limits are documented in [SECURITY.md](SECURITY.md).

Version 3.6.0 refines the reader workspace and result states, restores predictable keyboard focus, and avoids running the regression-test suite during normal Windows startup. Large custom logos use smaller display copies while the saved original is retained.

Version 3.6.1 adds actual download progress and rechecks operation ownership after modal confirmation dialogs, so a reconnect cannot be overwritten by another operation.

`SHA256SUMS.txt` covers repository files. Update feeds cover release archives. The release signing private key is never stored in this repository or in an application.

Version 3.6.2 adds compact **Läsare** and **App** sound buttons. Reader beeps and app cues are independent. Reader changes preserve LED colours and timings, keep a per-reader recovery record, and verify the device state before displaying success. Physical buzzer acceptance is pending.

Version 3.6.3 fixes Windows reader preparation when the USB-mode INTEGER uses a two-byte representation of the documented value. Unknown values and incorrect types remain blocked. The read-only connection diagnostic is available through `IT/Kontrollera-anslutning.cmd`; existing reader profiles and recovery files stay in place. The reported two-byte response is confirmed on a physical reader; the user has confirmed successful connection with 3.6.3 on that reader. Tag scanning and the remaining hardware matrix still need separate confirmation.

Version 3.6.4 keeps the reader connection fix and aligns the compact sound controls with Help. Windows branding uses a larger organization name and smaller subtitle, left-aligned aspect-fitted logos, and settings dialogs constrained to the current screen working area.

Version 3.6.5 adds a separate Windows sound backend for Gen1 firmware 04.02.0100, derived from the reader's supplied web-interface script. It reads the indicator table through the USB-bound `/ajax` interface and stores public sequence IDs 0, 1, 2 and 10. The original mode must be read and journalled before any change; only buzzer bits are changed, and readback must match. The legacy keyboard-wedge override must be off; the app never changes that switch. Physical Gen1 mute/unmute verification is still pending.

The Mac app remains CCID-only. This firmware rejects the APDU sound-table query with `noSuchName`; the newly identified Windows web read route is not implemented on Mac. Its reader sound button remains unavailable on that combination. App sound remains independent on both platforms.

Version 3.6.6 corrects the Gen1 repeat-byte validation: all documented values 0–255 are accepted and preserved, including static-event value 255. The physical reader response confirms the table shape; corrected mute/unmute still needs hardware verification. Windows reports now identify invalid table lengths versus unknown state flags without raw sequence values, and distinguish persistent recovery files from an active scan when an update is blocked.

Version 3.6.7 allows idle application updates with saved reader recovery. The installer holds the application lock, creates a bounded private byte-for-byte backup of all local JSON settings, verifies that original settings remain unchanged, and replaces only the separate program folder. Active reader operations remain blocked during updates. Reader recovery files are never deleted or hidden. Already-blocked versions through 3.6.6 need one manual installation because their old gate runs before downloading the fixed updater.

Version 3.6.8 separates installer preflight from the interactive regression suite. The historical `-SelfTestOnly` / `--self-test` installer arguments now compile/load and validate the package without opening application windows or touching readers or local settings. Full CI/IT suites use `-FullSelfTest` / `--full-self-test`. This compatibility also applies when an older helper installs 3.6.8. Windows restart claims the released application mutex correctly, and the updater hands off without reopening reader controls. A new-version announcement includes an **Uppdatera** button in the main window on both platforms; no IT settings are needed to download it.

Version 3.6.9 makes recovery from an interrupted Windows read available in the main window. The receptionist removes the tag and presses **Avsluta avbruten läsning**; the app restores only temporary read settings and checks the reader again. A **Försök ansluta igen** action handles common connection failures. When a signed update is available, **Uppdatera** downloads and installs it with one click and a progress bar, without an extra confirmation window. The reader's firmware is unchanged.
