# dialogs

Cross-platform native file dialogs, message boxes, desktop notifications, and system tray bindings for Lin via [`dynload`](https://github.com/lin-community/dynload)-backed dynamic shared-library loading.

## Features

- **Native File & Folder Dialogs**: `OpenFile`, `OpenFiles`, `SaveFile`, `SelectFolder` with structured `FileFilter` normalization and multi-select parsing.
- **Message Boxes, Input Boxes & Desktop Notifications**: `MessageBox` (`Info`, `Warning`, `Error`, `Question`; `Ok`, `OkCancel`, `YesNo`, `YesNoCancel`), `InputBox`, and `Notify`.
- **System Tray Model & FFI Bridge**: `TrayMenuItem` (items, checkboxes, submenus, separators), `TrayConfig` tree validation, and `TrayIcon` native lifecycle (`InitNative`, `Loop`, `Update`, `Exit`).
- **Safe Dynamic Runtime Loading (No Compile-Time Native Link Required)**: As of `0.1.3`, loads optional native shared libraries lazily via `dynload` (`SafeRegistry` + `ResolveCandidates`)—preserving active backends across failed reloads, retiring replaced handles safely, avoiding raw `dlopen`/`LoadLibraryA` calls in `dialogs`, and returning explicit `.Err(DialogError{ kind: .LibraryNotFound, ... })` when absent—ideal for headless CI and optional desktop integrations.

## Runtime Native Libraries & OS Support

| Capability | Shared Library | Env Override | macOS | Linux | Windows |
| --- | --- | --- | --- | --- | --- |
| File dialogs, message boxes, notifications | `tinyfiledialogs` (`libtinyfiledialogs.dylib` / `.so` / `tinyfiledialogs.dll`) | `LIN_DIALOGS_LIB` | AppKit / AppleScript via `libtinyfiledialogs.dylib` | GTK3 / Zenity / KDialog via `libtinyfiledialogs.so` | Win32 COM / Common Dialogs via `tinyfiledialogs.dll` |
| System tray icon & menu | `tray` (`libtray.dylib` / `.so` / `tray.dll`) | `LIN_TRAY_LIB` | Cocoa `NSStatusBar` via `libtray.dylib` | Ayatana / AppIndicator3 via `libtray.so` | Win32 `Shell_NotifyIcon` via `tray.dll` |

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

## Headless Testing

All option validation, filter formatting, path normalization, C-string escaping, menu tree validation, candidate library path resolution, and graceful `.LibraryNotFound` error handling are verified headlessly in `lin test` without opening any GUI windows.

## License

Apache-2.0
