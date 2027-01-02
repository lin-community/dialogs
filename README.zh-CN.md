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
"lin-community/dialogs" = "0.1.11"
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

## 性能基准（`Lin 0.22.0`）

使用 `lin bench --opt speed --time 100ms --samples 3 .`（`aarch64-macos`，`v0.1.11`）实测：

| 基准项 | 中位数 | 均值 | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: |
| `BenchFilterFormatting` | `1.6 us` | `1.6 us` | `530 B` | `13` |
| `BenchPathAndTextSanitization` | `1.7 us` | `1.7 us` | `280 B` | `7` |
| `BenchTrayConfigValidation` | `1.3 us` | `1.3 us` | `486 B` | `6` |
| `BenchAppleScriptEscapingAndArgv` | `3.1 us` | `3.5 us` | `1.5 KB` | `22` |
| `BenchUtf16LeEncoding` | `827.1 ns` | `843.1 ns` | `128 B` | `2` |
| `BenchMockDialogBackendDispatch` | `692.0 ns` | `702.7 ns` | `367 B` | `4` |

## 验证与平台边界披露（附录 H）

- **无头与跨目标验证**：所有选项校验、扩展名 `..` 路径穿越拦截、过滤器格式化、路径归一化、AppleScript / Zenity / UTF-16LE 转义模糊测试、托盘菜单高频更新、`MockDialogBackend` 故障注入与 8 协程 `--race`/`--ubsan` 压测（`17` 项通过，未设置 `LIN_DIALOGS_LIB`/`LIN_TRAY_LIB` 时跳过 `3` 项动态库真测）均已在 `native`、`x86_64-linux`、`x86_64-windows` 与 `wasm32-wasi` 全量通过：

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

- **附录 H（真实桌面 GUI 边界）**：真实交互式文件选择器、Win32 通用对话框、Linux Zenity / KDialog / Wayland Portal、macOS AppleScript 模态弹窗及物理系统托盘图标需要真实桌面 GUI 会话（`TinyfdBackend` / `TrayIcon` 另需运行时 `libtinyfiledialogs` / `libtray` 动态库）；无头 CI 确定性验证所有格式化、ABI 布局、转义安全与 `MockDialogBackend` 契约。

## 许可证

Apache-2.0
