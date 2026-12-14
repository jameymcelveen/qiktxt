# qiktxt

A sheet of paper for your desktop. You think about opening a file and it
is already there.

Site: qiktxt.com

## Why

Every editor I use is slow at the one moment I care about: the second
between deciding to open a file and seeing it. qiktxt does one thing.
It opens a text file fast, lets you type, and saves.

## What it is (v1)

A `<textarea>` in a desktop window. Nothing else.

- Open a file passed on the command line: `qtxt notes.txt`
- Open a file from the OS ("Open With", double-click, drag onto the icon)
- Start with no file: an empty sheet
- Edit plain text
- Save (Cmd/Ctrl+S) and Save As
- Warn before closing with unsaved changes
- Remember window size and position

## What it is not (v1)

No tabs. No syntax highlighting. No plugins. No settings screen. No
project tree. No AI. No telemetry. No network calls of any kind.

Features may come later. Each one has to prove it does not cost launch
time before it gets in.

## The one rule: speed

Launch time is the product. Every change is judged against it.

- Budget: window visible with the file's text in it, as fast as the
  platform allows. Set a number in milliseconds after the first
  measurement on real hardware, then never get slower.
- Measure cold start and warm start separately, on every release.
- No frontend framework. Plain HTML, CSS and TypeScript.
- No web fonts, no images, no splash screen.
- Load the file in Go and hand the text to the page; do not make the
  page ask for it after it renders.
- Test with a large file early. A plain `<textarea>` slows down on very
  large files; know where that line is and say so honestly in the UI.

## Stack

- Go for the app shell and file I/O
- Wails for the window. Wails uses the webview the operating system
  already ships (WebKit on macOS, WebView2 on Windows, WebKitGTK on
  Linux), so no browser is bundled with the app.
- TypeScript for the small amount of page code, no framework

Why not Electron: it ships its own Chromium and Node, which costs
download size, memory and launch time. Why not Tauri: same design as
Wails, but in Rust; Go is the language already in use here.

## Layout (planned)

```
qiktxt/
  main.go            window setup, start-up file argument
  app.go             open, save, save-as, unsaved-changes check
  frontend/
    index.html       the textarea
    src/main.ts      keyboard shortcuts, dirty flag, calls into Go
    src/style.css    the sheet of paper
  build/             icons and installer settings
  wails.json
  README.md
  CLAUDE.md          rules for AI-assisted work in this repo
```

## Getting started

Needs Go, Node and the Wails CLI. Check the current Wails docs for the
exact versions and commands before trusting these; they were written
before the project was scaffolded and have not been run here.

```
go install github.com/wailsapp/wails/v2/cmd/wails@latest
wails doctor          # checks this machine has what Wails needs
wails dev             # run with live reload
wails build           # produce the app for this OS
```

## Build order

1. Scaffold the Wails app with the plain TypeScript template; window
   shows an empty textarea.
2. Open a file from the command line and show its text.
3. Save and Save As, with the unsaved-changes warning.
4. OS file association and "Open With".
5. Remember window size and position.
6. Measure cold and warm launch; write the numbers here.
7. Installers for macOS, Windows and Linux.

## Open decisions

- Which file types qiktxt registers for by default
- Text encoding: UTF-8 only at first, or detect others
- Line endings: keep the file's own, or normalize
- Stay resident after the last window closes (faster next open) or
  quit fully
- License
- Wails v2 or v3 (pick whichever is the stable release when work starts)

## Status

Idea and domain only. No code yet.
