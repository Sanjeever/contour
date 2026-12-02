# Contour 终端配置

Windows 和 macOS 共用一份 [contour.yml](contour.yml)。默认配置方案 `main` 使用 PowerShell 7，标签名随当前目录更新。标签栏常驻，点击 `+` 或按 `Ctrl + Shift + T` 即可新建标签页。终端链接在悬停时显示蓝色下划线。

## 使用配置

两端都需要安装 Contour、PowerShell 7 和以下字体。Contour 通过 `PATH` 查找 `pwsh`，从桌面启动时也需要能找到它。

- 英文和代码使用 [Cascadia Mono](https://github.com/microsoft/cascadia-code/releases)。
- 简体中文使用 [Noto Sans Mono CJK SC](https://github.com/notofonts/noto-cjk/blob/main/Sans/README.md)。

在 Windows 或 macOS 上运行以下命令，即可从独立目录试用这份配置。命令需要 Git 和 Contour 在 `PATH` 中。

```powershell
git clone https://github.com/Sanjeever/contour.git
cd contour
contour terminal config ./contour.yml
```

日常使用时，将配置放在对应平台的默认位置。详见 [Contour 配置文档](https://contour-terminal.org/configuration/)。

| 平台 | 默认配置路径 |
| --- | --- |
| Windows | `%LOCALAPPDATA%\contour\contour.yml` |
| macOS | `~/.config/contour/contour.yml`，设置过 `XDG_CONFIG_HOME` 时使用 `$XDG_CONFIG_HOME/contour/contour.yml` |

配置已开启自动重载。更改 Shell 或启动参数后，新开标签即可使用。调整紧凑终端栏的样式或字号后，需要重启 Contour。运行 `contour font-locator config ./contour.yml profile main` 可以在仓库目录核对实际匹配的字体。

## 记录变更

调整配置后，在仓库目录运行 `git diff -- contour.yml` 查看改动。提交信息使用英文作用域和简体中文摘要，例如 `chore(config): 调整默认字体`。窗口位置、命令面板历史和 Qt 缓存保留在本机，具体规则见 [.gitignore](.gitignore)。
