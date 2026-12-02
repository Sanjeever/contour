# Contour 终端配置

本仓库管理 Windows 上的 Contour 终端配置。默认配置方案 `main` 启动 PowerShell 7，使用 Cascadia Mono 字体，中文回退字体为 Microsoft YaHei UI。详见 [contour.yml](contour.yml)。

## 使用配置

本机 Contour 默认读取 `%LOCALAPPDATA%\contour\contour.yml`。当前仓库就在这个目录，直接编辑文件即可。配置已开启自动重载。

在另一台已安装 Git 和 Contour 的 Windows 机器上，可以在 PowerShell 中运行以下命令，用这份配置打开新窗口。

```powershell
git clone https://github.com/Sanjeever/contour.git
Set-Location .\contour
contour terminal config .\contour.yml
```

`main` 使用的 PowerShell 路径是 `C:\Program Files\PowerShell\7\pwsh.exe`。安装位置不同时，修改 `profiles.main.shell`。

## 记录变更

调整配置后，在仓库目录运行 `git diff -- contour.yml` 查看改动。提交信息使用英文作用域和简体中文摘要，例如 `chore(config): 调整默认字体`。窗口位置、命令面板历史和 Qt 缓存保留在本机，具体规则见 [.gitignore](.gitignore)。
