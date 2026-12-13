<p align="center">
  <img src="https://github.com/quectoTools/quectoTools/blob/036f9d34f79d2484deffde34f349fe52611e3f43/githubLogo.svg" width="160" alt="quectoTools Logo" />
</p>
<h1 align="center">quectoTools</h1>
<p align="center">Lightweight, zero-bloat utilities for everyday workflows.</p>

# Changelog

All notable changes to **AlwaysOnTop** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com),
and this project adheres to [Semantic Versioning](https://semver.org).

## [Unreleased]

## v1.0.0 - 2026-11-23
### Added
- Initial release of `AlwaysOnTop.bat` and `AlwaysOnTop.ps1`.
- Click-to-target window selection using cursor hit-testing (`WindowFromPoint` and `GetAncestor` with `GA_ROOT`).
- Automatic toggle between `HWND_TOPMOST` (`-1`) and `HWND_NOTOPMOST` (`-2`) via `SetWindowPos`.
- Edge-triggered mouse button detection (`GetAsyncKeyState`) to prevent accidental double-click misfires.
- Console self-exclusion via `GetConsoleWindow()` and desktop/taskbar shell filtering (`Progman`, `WorkerW`, `Shell_TrayWnd`, `Shell_SecondaryTrayWnd`).
- Post-operation verification of `WS_EX_TOPMOST` (`0x8`) via `GetWindowLongPtrW` / `GetWindowLongW` for 64-bit and 32-bit compatibility.
- Esc-key cancellation and explicit Win32 error reporting.
