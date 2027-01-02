# dialogs

English | [简体中文](README.zh-CN.md)

Cross-platform native file dialogs, message boxes, desktop notifications, and system tray bindings for [Lin](https://github.com/linlang-dev/lin) (`>= 0.22.0`), combining [`dynload`](https://github.com/lin-community/dynload)-backed dynamic shared libraries (`tinyfiledialogs` + `tray`) with zero-DLL native OS fallback backends and a testable `DialogBackend` DIP trait.

> **Note:** This is an `(ffi)` package (`lin.toml` omits `pure`). All core validation, escaping, mock dispatch, and native fallback formatting tests run headlessly in CI.

## Requirements

- **Lin**: `>= 0.22.0`
- **Dependency**: `"lin-community/dynload" = ">=0.1.2"`

## Installation

```toml
[dependencies]
"lin-community/dialogs" = "0.1.11"
```

## Features

- **Native File & Folder Dialogs**: `OpenFile`, `OpenFiles`, `SaveFile`, `SelectFolder` with structured `FileFilter` normalization and multi-select parsing.
- **Message Boxes, Input, Color & Notifications**: `MessageBox` (`Info`, `Warning`, `Error`, `Question`; `Ok`, `OkCancel`, `YesNo`, `YesNoCancel`), `InputBox`, `PasswordBox`, `ColorChooser`, `Notify`, and `Beep`.
- **System Tray Model & Callbacks**: `TrayMenuItem` (items, checkboxes, submenus, separators), `TrayConfig` tree validation, tray callbacks, and `TrayIcon` native lifecycle (`InitNative`, `Loop`, `Update`, `Exit`).
- **DIP Architecture & Backends (`src/backend.lin`)**:
  - `DialogBackend` trait for dependency injection and deterministic testing.
  - `TinyfdBackend` (8/8 `tinyfd_*` + 4/4 `tray_*` dynamic symbols via `dynload`).
  - `AutoFallbackBackend` with zero-DLL native OS fallback implementations for macOS (`backend_macos.lin`), Windows (`backend_windows.lin`), and Linux (`backend_linux.lin`), plus `backend_unsupported.lin` stub.
  - `MockDialogBackend` with configurable responses and call recording (`MockDialogCall`).
- **Safe Dynamic Runtime Loading**: Loads optional shared libraries lazily via `dynload`, preserving active backends across failed reloads and returning explicit `.Err(DialogError{ kind: .LibraryNotFound, ... })` when absent. Includes safe handle lifetime management for single-reference `.dylib` loading.

## Runtime Native Libraries & OS Support

| Capability | Shared Library | Env Override | Zero-DLL Fallback |
| --- | --- | --- | --- |
| File dialogs, message boxes, notifications | `libtinyfiledialogs.dylib` / `.so` / `tinyfiledialogs.dll` | `LIN_DIALOGS_LIB` | macOS / Windows / Linux native backends |
| System tray icon & menu | `libtray.dylib` / `.so` / `tray.dll` | `LIN_TRAY_LIB` | Explicit `.LibraryNotFound` when absent |

You can also explicitly point to a shared library at runtime via `dialogs.LoadDialogLibraryFrom(path)` or `dialogs.LoadTrayLibraryFrom(path)`.

### Building `libtinyfiledialogs` from source (optional)

```sh
# macOS
cc -O2 -dynamiclib -o libtinyfiledialogs.dylib tinyfiledialogs.c

# Linux
cc -O2 -shared -fPIC -o libtinyfiledialogs.so tinyfiledialogs.c

# Windows (MSVC)
cl /O2 /LD tinyfiledialogs.c user32.lib comdlg32.lib ole32.lib shell32.lib /Fe:tinyfiledialogs.dll
```

## Quick Start

```lin
import dialogs

pub fun Main() {
	let opts = dialogs.OpenFileOptions.New().WithTitle("Open Document").AddFilter(dialogs.FileFilter.New("Markdown", ["md", "markdown"]))

	match dialogs.OpenFile(opts) {
		.Ok(.Some(path)) => Println("Selected: " + path)
		.Ok(.None) => Println("Cancelled")
		.Err(e) => Println("Dialog unavailable: " + e.ToString())
	}

	let msg = dialogs.MessageBoxOptions.New("Confirm Exit", "Save changes before quitting?").WithKind(.Question).WithButtons(.YesNoCancel)
	if let .Ok(btn) = dialogs.MessageBox(msg) {
		Println("Button: " + btn.ToString())
	}
}
```

## Benchmarks (`Lin 0.22.0`)

Measured with `lin bench --opt speed --time 100ms --samples 3 .` (`aarch64-macos`, `v0.1.11`):

| Benchmark | Median | Mean | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchFilterFormatting` | `1.6 us` | `1.6 us` | `530 B` | `13` |
| `BenchPathAndTextSanitization` | `1.7 us` | `1.7 us` | `280 B` | `7` |
| `BenchTrayConfigValidation` | `1.3 us` | `1.3 us` | `486 B` | `6` |
| `BenchAppleScriptEscapingAndArgv` | `3.1 us` | `3.5 us` | `1.5 KB` | `22` |
| `BenchUtf16LeEncoding` | `827.1 ns` | `843.1 ns` | `128 B` | `2` |
| `BenchMockDialogBackendDispatch` | `692.0 ns` | `702.7 ns` | `367 B` | `4` |

## Verification & Platform Boundary Disclosure (Appendix H)

- **Headless / Cross-Target Verification**: All option validation, extension traversal rejection (`..`), filter formatting, path normalization, AppleScript/Zenity/UTF-16LE escaping fuzzing, tray menu churn, `MockDialogBackend` fault injection, and 8-worker `--race`/`--ubsan` tests (`17` passing; `3` env-gated dylib smoke tests skipped when `LIN_DIALOGS_LIB`/`LIN_TRAY_LIB` are unset) pass across `native`, `x86_64-linux`, `x86_64-windows`, and `wasm32-wasi`:

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --deny-warnings --target x86_64-linux .
lin check --deny-warnings --target x86_64-windows .
lin check --deny-warnings --target wasm32-wasi .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

- **Appendix H (Interactive Desktop GUI Boundary)**: Live interactive OS file choosers, Win32 common dialogs, Linux Zenity/KDialog/Wayland portals, macOS AppleScript modal sheets, and physical system tray icons require a real desktop GUI session and (for `TinyfdBackend` / `TrayIcon`) runtime `libtinyfiledialogs` / `libtray` shared libraries. Headless CI validates all formatting, ABI layout, escaping, and `MockDialogBackend` contracts deterministically.

## License

Apache-2.0
