# dialogs

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin)（`>= 0.22.0`）的跨平台原生文件对话框、消息框、桌面通知与系统托盘绑定库，结合基于 [`dynload`](https://github.com/lin-community/dynload) 的动态共享库加载（`tinyfiledialogs` + `tray`）、零 DLL 三端原生系统回退后端以及可测的 `DialogBackend` DIP 抽象。

> **说明：** 本包为 `(ffi)` 绑定包（`lin.toml` 有意省略 `pure` 字段）。所有参数校验、转义、Mock 分派与原生回退格式化测试均可在无头 CI 中运行。

## 环境要求

- **Lin**：`>= 0.22.0`
- **依赖**：`"lin-community/dynload" = ">=0.1.2"`

## 安装

```toml
[dependencies]
"lin-community/dialogs" = "0.1.10"
```

## 功能特性

- **原生文件与文件夹对话框**：`OpenFile`、`OpenFiles`、`SaveFile`、`SelectFolder`，支持结构化 `FileFilter` 归一化与多选结果解析。
- **消息框、输入框、取色器与通知**：`MessageBox`（`Info`、`Warning`、`Error`、`Question`；`Ok`、`OkCancel`、`YesNo`、`YesNoCancel`）、`InputBox`、`PasswordBox`、`ColorChooser`、`Notify` 与 `Beep`。
- **系统托盘模型与回调**：`TrayMenuItem`（普通项、复选框、子菜单、分隔线）、`TrayConfig` 菜单树校验、托盘回调以及 `TrayIcon` 原生生命周期管理（`InitNative`、`Loop`、`Update`、`Exit`）。
- **DIP 架构与多后端（`src/backend.lin`）**：
  - `DialogBackend` trait，支持依赖注入与确定性单元测试。
  - `TinyfdBackend`（通过 `dynload` 动态加载 8/8 `tinyfd_*` 与 4/4 `tray_*` 符号）。
  - `AutoFallbackBackend`，内置零 DLL 的 macOS（`backend_macos.lin`）、Windows（`backend_windows.lin`）、Linux（`backend_linux.lin`）原生系统回退后端，以及 `backend_unsupported.lin` 占位回退。
  - `MockDialogBackend`，支持预设返回值与调用记录（`MockDialogCall`）。
- **安全动态运行时加载**：通过 `dynload` 按需惰性加载可选共享库，重载失败时保留当前活动后端，缺库时返回显式 `.Err(DialogError{ kind: .LibraryNotFound, ... })`，并包含单引用 `.dylib` 安全句柄生命周期管理。

## 运行时原生库与系统支持

| 能力 | 共享库 | 环境变量覆盖 | 零 DLL 原生回退 |
| --- | --- | --- | --- |
| 文件对话框、消息框、通知 | `libtinyfiledialogs.dylib` / `.so` / `tinyfiledialogs.dll` | `LIN_DIALOGS_LIB` | macOS / Windows / Linux 原生后端 |
| 系统托盘图标与菜单 | `libtray.dylib` / `.so` / `tray.dll` | `LIN_TRAY_LIB` | 缺库时显式返回 `.LibraryNotFound` |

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

## 性能基准

参考中位数（`aarch64-macos`）：

| 基准项 | 中位数 |
| :--- | :---: |
| `BenchFilterFormatting` | `1.6 us` |
| `BenchAppleScriptEscapingAndArgv` | `3.0 us` |
| `BenchUtf16LeEncoding` | `749.3 ns` |
| `BenchMockDialogBackendDispatch` | `572.0 ns` |

## 无头测试

所有选项校验、过滤器格式化、路径归一化、C 字符串转义、菜单树校验、候选库路径解析、`MockDialogBackend` 分派与 `.LibraryNotFound` 错误处理均可在 `lin test` 中无头验证，无需弹出任何 GUI 窗口。

## 许可证

Apache-2.0
