# CLAUDE.md

## Project

Dispatch Console: a Windows PC radio dispatch console for the Motorola XTL5000 consolette (W7 control head). It
transmits with tone remote control (TRC) audio through a PLN1687 tone remote board, and controls and reads the radio
over SB9600 through a RIB on a COM port. Features include channel/zone select, the radio's display readback, alert
tones and two-tone paging, recording, footswitch and global hotkeys, CPS codeplug import, and a simulated-radio
Test mode. Independent open-source project (GPL v3), not Motorola software.

## Build and test

- `Verify.cmd` builds and runs the self-test (`ConsoleVerify.cs`). It must end with two PASS lines. Run it after
  every change.
- `Build_And_Run.cmd` builds `build\DispatchConsole.exe` with the `csc.exe` that ships in .NET Framework 4.x and
  starts it. There is no Visual Studio project or NuGet.
- A new `.cs` file must be added to the file list and compile line in **both** `Build_And_Run.cmd` and `Verify.cmd`.

## Rules

- **C# 5 only, ASCII-only source.** The code has to compile with the compiler built into Windows: no `?.`, `$""`,
  `nameof`, expression-bodied members or other C# 6+ features, and no non-ASCII characters in source files.
- WinForms, .NET Framework 4, references limited to System, System.Core, System.Drawing, System.Windows.Forms and
  System.Xml.
- Don't weaken the transmit safety gates (receive-only channels, channel-change lockout, radio/console channel
  mismatch, PTT timeout, Escape = STOP ALL).
- Department-specific content belongs in `branding/` (`brand.ini`, `logo.png`, `app.ico`), never in code.
- `cps/Example_XTL5000_Channels.csv` is a fictional codeplug used by the self-test. Keep it fictional.
- Record user-visible changes in `CHANGELOG.md`.

## Layout

- `ConsoleWindow*.cs`: main window (split into Live, Operations and Tabs partials)
- `Sb9600.cs`: SB9600/RIB protocol. `TrcAudio.cs`: tone remote transmit. `ReceiveAudio.cs`, `Recorder.cs`: receive
  and recording
- `CpsImport.cs`: CPS CSV codeplug import. `Branding.cs`, `UiTheme.cs`: branding and themes
- Docs: `README.md`, `USER_GUIDE.md`, `HARDWARE_SETUP.md`, `CPS_INTEGRATION.md`, `OPERATOR_CARD.md`, `SOURCES.md`
