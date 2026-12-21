# Changelog

Version = tag.

## 0.0.7

- Release only: the release caller pin moves to the release workflow in which a planned Windows leg must succeed or nothing is published (0.0.5 and 0.0.6 were published with the Linux files only after the Windows runner flaked). Same code as 0.0.5. Working version, only lightly tested.

## 0.0.6

- Release only: v0.0.5 was published with the Linux files only (the Windows leg failed three times on a runner startup flake and the release refuses to replace published assets). Same code as 0.0.5. Working version, only lightly tested.

## 0.0.5

- Fix: the default folder is now the capture folder of the person (`fs_module_capture::default_folder()`, the folder the capture program reads), so a picture the tool takes shows in the grid; before it wrote `./captures`. `--dir` still overrides. An existing folder that other users can reach (Unix: any right for group or others) is refused; a new folder is made private. Needs `fs-module-capture` 0.0.9. Working version, only lightly tested; Windows: the folder of the person is the protection (an access list like the service is a card).

## 0.0.4

- New optional flag `--path "Help > About"` for `shot`: the screen path of the picture (how the screen was reached). The text is read at the edge into the library's `ScreenPath` (rules in `fs-module-capture` 0.0.5), stored with the picture through `Session::set_path`, and shown as a last column by `list` (`-` when there is none). A broken path is a usage error with the library's code `E_BAD_SCREEN_PATH` (exit 2); `--path` with any command but `shot` is a usage error too.
- Needs `fs-module-capture` 0.0.5. A session folder written with a path cannot be read by older tools (the index has a new column).
- `list` has one more column.

## 0.0.3

First release that builds. Tags v0.0.1 (release workflow lacked `packages: write`) and v0.0.2 (tagged without a version commit; the semver step of the tag check fails for a crate without a library target) are dead tags and are not reused. No code change since 0.0.1.

## 0.0.1

Working version. The command line of the capture family, moved here from `fs-module-capture` (crate `fs-module-capture-cli`, history in that repository); the binary is now `fs-tool-capture`, because the bare name `fs-capture` belongs to the program.
- Commands: `screens`, `windows`, `shot --window/--title`, `shot --primary/--screen` (whole screen only with `--full-screen`), `list`, `delete`, `zip`, `--version`.
- Only this package carries screen code (xcap). The module package `fs-module-capture` stays free of it.
- Linux works on X11 sessions only for now (no way on Wayland yet); Windows works.
- Not done yet (card): the command drives the library through `ShotWays` instead of one source.
- Auf Deutsch: Arbeitsfassung. Die Kommandozeile der Aufnahme-Familie, aus `fs-module-capture` hierher verschoben; das Programm heißt jetzt `fs-tool-capture`. Nur dieses Paket enthält Bildschirmcode. Linux geht vorerst nur in X11-Sitzungen, Windows geht.
