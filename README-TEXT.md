# Impulse Tracker — Native Windows Port

A free native Windows x64 port of Impulse Tracker 2.14 by Jeffrey Lim.
Independent Windows port by **dYNAX / Tessera**.

Current free release: **Classic Lite 0.3.2 Beta**.
[Features](README.md) · [Changelog](CHANGELOG.md) · [Release notes](RELEASE-NOTES.md)

## DOWNLOAD AND RUN

[Download Classic Lite 0.3.2 Beta](https://tessera.tv/downloads/classic/0.3.2/ImpulseTracker-Classic-Lite-0.3.2-Portable.zip)

1. Extract the entire ZIP into a writable local folder.
2. Run `impulse-tracker.exe`. No installer or administrator access is required.
3. Press **F9** to load a module, **F5** to play and **F8** to stop.
4. Press **Ctrl+Shift+G** to switch between Classic and HQ; **Alt+Enter** toggles fullscreen.

Windows 10/11 x64. Keep the folder together: portable settings are saved beside
the executable. Do not run from inside the ZIP or a protected system directory.
When updating, extract into a new folder and keep your previous folder and songs.
The executable is unsigned and Windows may ask you to confirm the publisher.

The expected ZIP SHA256 is listed in [RELEASE-NOTES.md](RELEASE-NOTES.md).
The current download is hosted on Tessera; older GitHub release assets are historical.

## FREE EDITION

Classic Lite includes Classic/HQ layouts, CRT display effects, pattern and
instrument editing, F5 channel/scopes views, Windows audio and MIDI, online module
browsing, ZIP browsing, music-reactive Demo scenes and the ANSI/NFO viewer.
Load IT, S3M, XM, MOD, MTM and 669 modules; saving uses IT format.
Imported songs are converted to the editor model. Keep backups of original files.

VST3 hosting, built-in Studio synthesizers and AI Assistant are not included.
[Impulse Tracker Studio](https://tessera.tv/studio) is a separate paid edition.
See its [features and current limitations](https://tessera.tv/studio/features).
You can also explore the [Web Player](https://tessera.tv/studio/web-player).

## AUDIO AND WAV EXPORT

Open **Shift+F5** for audio settings. Choose WASAPI shared, an installed ASIO
driver, or waveOut. Available interpolation modes are Nearest, Linear, Cubic,
Sinc8 and Sinc16; the default is Linear. Interpolation applies to playback and WAV export.
Boundary declick and output peak protection are separately selectable.

**File Menu > Render WAV** exports stereo audio. External MIDI hardware audio
is not captured. Device-specific ASIO and MIDI behavior depends on your hardware
and drivers; this beta does not promise bit-identical DOS output or complete
compatibility with every historical module.

## EXAMPLE MODULES

Example songs retain their separate rights. See the package's
`licenses/SONG-CREDITS.md` and this repository's [song credits](SONG-CREDITS.md).
They are not covered by the program's BSD license.

## CREDITS AND LICENSE

Original Impulse Tracker: **Jeffrey Lim**.
Native Windows port and Studio: **dYNAX / Tessera**.
This is an independent project; no endorsement by the original author is implied.

Original code terms are preserved in [LICENSE](LICENSE). See
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and the downloadable package's
`licenses/` directory for dependency and asset notices.

This repository distributes the Windows application and its documentation.
The native port's source code is not included.

## REPORTING PROBLEMS

Use this repository's [Issues](https://github.com/qo0d/impulse-tracker-win/issues).
Include edition, version, Windows version, audio/MIDI device, steps to reproduce
and expected behavior. Share a reproducing module only if you have permission.
