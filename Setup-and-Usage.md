# 安装与使用 / Setup and usage

## 安装 / Install

从 [GitHub Releases](https://github.com/Jane84894/LuxLink/releases/latest) 下载 Apple 芯片版 DMG 或 ZIP。DMG 安装时把 `LuxLink.app` 拖到 Applications；ZIP 安装时解压后把 App 移入 Applications。打开应用后，LuxLink 图标会出现在菜单栏。

Download the Apple silicon DMG or ZIP from [GitHub Releases](https://github.com/Jane84894/LuxLink/releases/latest). Move `LuxLink.app` to Applications, then launch it from there.

发布版为 ad hoc 签名。首次打开若出现 macOS 验证提示，请先确认下载来源，再按 [Apple 的说明](https://support.apple.com/zh-cn/102445)操作。

## 从源码构建 / Build from source

需要 Xcode 命令行工具。项目根目录执行：

```sh
git clone https://github.com/Jane84894/LuxLink.git
cd LuxLink
./Scripts/build_and_install.sh
open build/LuxLink.app
```

安装到 `/Applications` 会替换该目录中的已有版本：

```sh
./Scripts/build_and_install.sh --install
open /Applications/LuxLink.app
```

## 首次设置 / First setup

1. 连接外接显示器；若显示器菜单提供 DDC/CI 开关，请启用它。
2. 打开菜单栏面板，确认显示器已识别；未出现时点重新扫描。经扩展坞连接时，可尝试直连 Mac 后再次扫描。
3. 需要内外屏联动时选择同步模式，并用校准向导或校准曲线匹配两块屏幕的亮度。校准需要 MacBook 内屏和扩展显示模式。
4. 选择昼夜定时以设置按时间变化的亮度，或选纯手动直接控制外接屏。
5. 主设置中的显示器配置可设置每屏模式、最低亮度、分组和偏移；预设可用于保存常用场景。

Negative values on the external brightness slider use software dimming. Shortcuts: `⌥F1` or `⌃⌥↓` to dim; `⌥F2` or `⌃⌥↑` to brighten. These shortcuts do not require Accessibility permission.

## 命令行 / Command line

安装脚本在 `/opt/homebrew/bin` 存在且可写时会创建 `luxlink` 命令。菜单栏 App 需正在运行，才能使用模式切换或软件调光命令：

```sh
luxlink status
luxlink set brightness 55
luxlink mode manual
luxlink --help
```

也可运行应用包内可执行文件，例如 `/Applications/LuxLink.app/Contents/MacOS/LuxLink set brightness 45`。

## 诊断 / Diagnostics

调光异常时，在 **主设置 → 配置保存与系统** 复制诊断报告。报告包含近期 DDC 读写、重连和软件调光回退记录，但会省略显示器名称和序列号。分享前仍建议自行检查报告内容。
