# dialogs

通过 [`dynload`](https://github.com/lin-community/dynload) 动态加载共享库实现的 Lin 跨平台原生文件对话框、消息框、桌面通知与系统托盘绑定。

## 功能特性

- **原生文件与文件夹对话框**：`OpenFile`、`OpenFiles`、`SaveFile`、`SelectFolder`，支持结构化 `FileFilter` 归一化与多选结果解析。
- **消息框、输入框与桌面通知**：`MessageBox`（`Info`、`Warning`、`Error`、`Question`；`Ok`、`OkCancel`、`YesNo`、`YesNoCancel`）、`InputBox` 与 `Notify`。
- **系统托盘模型与 FFI 桥接**：`TrayMenuItem`（普通项、复选框、子菜单、分隔线）、`TrayConfig` 菜单树校验以及 `TrayIcon` 原生生命周期管理（`InitNative`、`Loop`、`Update`、`Exit`）。
- **安全动态运行时加载（无需编译期原生链接）**：通过 `dynload`（`SafeRegistry` + `ResolveCandidates`）按需惰性加载可选原生共享库——重载失败时保留当前活动后端，安全回收被替换句柄，避免在 `dialogs` 中直接调用原始 `dlopen`/`LoadLibraryA`，并在缺库时返回显式 `.Err(DialogError{ kind: .LibraryNotFound, ... })`——适合无头 CI 与可选桌面集成场景。

## 运行时原生库与系统支持

| 能力 | 共享库 | 环境变量覆盖 | macOS | Linux | Windows |
| --- | --- | --- | --- | --- | --- |
| 文件对话框、消息框、通知 | `tinyfiledialogs`（`libtinyfiledialogs.dylib` / `.so` / `tinyfiledialogs.dll`） | `LIN_DIALOGS_LIB` | 通过 `libtinyfiledialogs.dylib` 调用 AppKit / AppleScript | 通过 `libtinyfiledialogs.so` 调用 GTK3 / Zenity / KDialog | 通过 `tinyfiledialogs.dll` 调用 Win32 COM / Common Dialogs |
| 系统托盘图标与菜单 | `tray`（`libtray.dylib` / `.so` / `tray.dll`） | `LIN_TRAY_LIB` | 通过 `libtray.dylib` 调用 Cocoa `NSStatusBar` | 通过 `libtray.so` 调用 Ayatana / AppIndicator3 | 通过 `tray.dll` 调用 Win32 `Shell_NotifyIcon` |

也可以在运行时通过 `dialogs.LoadDialogLibraryFrom(path)` 或 `dialogs.LoadTrayLibraryFrom(path)` 显式指定共享库路径。

### 从源码构建 `libtinyfiledialogs`（可选）

```sh
# macOS
cc -O2 -dynamiclib -o libtinyfiledialogs.dylib tinyfiledialogs.c

# Linux
cc -O2 -shared -fPIC -o libtinyfiledialogs.so tinyfiledialogs.c

# Windows (MSVC)
cl /O2 /LD tinyfiledialogs.c user32.lib comdlg32.lib ole32.lib shell32.lib /Fe:tinyfiledialogs.dll
```

## 快速开始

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

## 无头测试

所有选项校验、过滤器格式化、路径归一化、C 字符串转义、菜单树校验、候选库路径解析以及 `.LibraryNotFound` 优雅错误处理均在 `lin test` 中无头验证，无需弹出任何 GUI 窗口。

## 许可证

Apache-2.0
