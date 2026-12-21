# fs-tool-capture

Command line tool of the FreeSynergy capture family: screenshots of single windows, collected in a session folder and bundled as a ZIP. A WHOLE screen is taken only with the explicit flag `--full-screen`. Built with help from Claude (AI).

This is the only package of the family that can read a screen. The module package `fs-module-capture` and the program `fs-capture` only show pictures that exist.

```
fs-tool-capture screens                  # list screens
fs-tool-capture windows                  # list windows
fs-tool-capture shot --title "Notepad"   # the one window whose title contains the text (default way)
fs-tool-capture shot --window 12         # one window by number
fs-tool-capture shot --title "About" --path "Help > About"   # also store how the screen was reached
fs-tool-capture shot --primary --full-screen   # a WHOLE screen: only with the explicit flag
fs-tool-capture list
fs-tool-capture delete 2
fs-tool-capture zip photos.zip           # never overwrites an existing file
fs-tool-capture --version
```

Where the pictures go: the capture folder of the person (the one the capture program shows; `--dir` picks another one). An existing folder that other users can reach is refused on Unix.

Limits:
- Windows works. Linux works on X11 sessions; on Wayland the underlying library may use the desktop portal (GNOME Shell, wlroots) for a whole screen with `--full-screen`; a proper portal way with a person's choice is not built yet.
- Honest limit of the protection: any program of the same operating-system user can read the screen too. The consent flag `--full-screen` only guards against accidents, not against a program of the same user.
- It is meant for a person, a test VM or a CI runner, not for an AI process on a person's desktop.

Licence: MIT OR Apache-2.0.
