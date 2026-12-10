# Changelog

Version = tag.

## 0.0.3

First release that builds. Tags v0.0.1 (release workflow lacked `packages: write`) and v0.0.2 (tagged without a version commit; the semver step of the tag check fails for a crate without a library target) are dead tags and are not reused. No code change since 0.0.1.

## 0.0.1

Working version. The command line of the capture family, moved here from `fs-module-capture` (crate `fs-module-capture-cli`, history in that repository); the binary is now `fs-tool-capture`, because the bare name `fs-capture` belongs to the program.
- Commands: `screens`, `windows`, `shot --window/--title`, `shot --primary/--screen` (whole screen only with `--full-screen`), `list`, `delete`, `zip`, `--version`.
- Only this package carries screen code (xcap). The module package `fs-module-capture` stays free of it.
- Linux works on X11 sessions only for now (no way on Wayland yet); Windows works.
- Not done yet (card): the command drives the library through `ShotWays` instead of one source.
- Auf Deutsch: Arbeitsfassung. Die Kommandozeile der Aufnahme-Familie, aus `fs-module-capture` hierher verschoben; das Programm heißt jetzt `fs-tool-capture`. Nur dieses Paket enthält Bildschirmcode. Linux geht vorerst nur in X11-Sitzungen, Windows geht.
